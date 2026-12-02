# Tanzania / LPX-40 board straps, Enablers and ROM: reverse-engineering notes

Which resistor and jumper settings on the Tanzania logic board (Apple LPX-40 design: Power Macintosh 4400, Motorola StarMax 3000/4000, UMAX Aegis) let the firmware tell one model from another? Work in progress, last updated 2 December 2026. Facts, inferences and open hypotheses are labeled as such.

## 1. Sources and conventions

- ROM: Motorola 4400/7220 image, 4 MB, part 58F03416, MD5 8547e4ba18bdd6d2c9e552802173fdc5, split into components with tbxi (68k ROM, ExceptionTable, NanoKernel, HWInit, OpenFW) and analyzed in Ghidra 12.2. Component offsets from Configfile-1: ExceptionTable +0x300000, NanoKernel +0x310000, HWInit +0x320000, OpenFW +0x330000.
- Documents: Apple Developer Notes for the LPX-40 logic board and the Power Macintosh 4400; the Andreas Kann page on Tanzania I + II (Wayback capture of 8 February 2021); System Enablers 826 and 827; board photos of a PowerMac 4400, a StarMax 3000, a StarMax 4000 and a UMAX Aegis.
- Conventions: **G/D** = left/right, the position of a resistor on the board or of a jumper on its header. **H/L** = high/low, the same setting seen electrically. Strap groups are numbered S1 to S6 on J33. "Pair" means two neighboring resistors of which at most one is fitted.
- Gestalt machine IDs listed in the LPX-40 note: 511 MFM floppy, manual eject, soft power; 514 GCR, auto-eject, soft power; 516 MFM, manual eject, hard power; 517 GCR, auto-eject, hard power; 518 MFM, auto-eject, soft power; 519 MFM, auto-eject, hard power. The 4400 is documented as 515, which the LPX-40 table does not list.
- Kann page: feature options select CPU-ID, MFM floppy, GCR floppy, PS/2 ports and 10BaseT; pin 11 high gives Gestalt 515, pin 11 low gives 514; "all others are currently unknown".

## 2. Board photos

### 2.1 How the strap blocks are built

Each strap group is a pair of surface-mount resistors. The lower pads of both resistors are joined by a short trace, and one trace runs from there to the middle pin of a three-pin group on the header. Each upper pad has a via to a power plane. Fitting one resistor of the pair therefore pulls the strap line toward one level, and fitting the other pulls it to the opposite level. The outer pins of each group are for a jumper.

### 2.2 The G/D rule

The resistor on the side of the lower pin number is G (pins n, n+1); the other is D (pins n+1, n+2). Applied to J33 on the StarMax 4000 (R374, R377, R378, R396, R398, R401 fitted) it gives the profile G-D-G-G-G-D. The same six resistors are fitted on the StarMax 3000 photos. The StarMax 3000/200 and 5000 profile published by Kann is the same, so six readings out of six agree under one rule (chance of agreement: 1 in 64).

### 2.3 J33 (Feature Option)

J33 is a 2x9 header, not 2x6. Pin 1 is square. Row 1 to 9 carries S1 to S3 (middle pins 2, 5, 8) and row 10 to 18 carries S4 to S6 (middle pins 11, 14, 17). Traces from the middle pins of the lower row go toward the 74LCX244 octal buffer U43, so the straps are read over the bus. The 4400 photo is too low-resolution to read the fitted resistors.

### 2.4 J16 (CPU ID)

J16 has four groups. Only pins 1 to 3 and 7 to 9 are drilled; the other six are filled pads. Fitted resistors, with groups numbered by pins (1-3, 4-6, 7-9, 10-12):

| Board | Fitted | Groups as G/D |
| --- | --- | --- |
| PowerMac 4400 (603e) | R253, R236, R252, R234 | D, G, G, G |
| StarMax 3000 | R253, R236, R255, R231 | G, D, G, G |
| StarMax 4000 (PowerPC 604 class, 200 MHz) | R253, R236, R255, R231 | G, D, G, G |

The two left-hand pairs are identical everywhere. The two right-hand pairs (R252/R255 and R231/R234) differ between the 4400 and both StarMax boards, even though the StarMax 3000 and 4000 carry different processors (if the 3000 is a 603e). A 604e can also be detected through the PVR register. J16 therefore looks like a model identifier, not a processor selector.

### 2.5 J3 (CPU Option)

The pairs are (R1/R2), (R8/R9), (R21/R22) and (R23/R24), and every row of Kann's multiplier table fits exactly one resistor of each pair. In each pair one resistor is 51 ohm (R1, R8, R21, R23) and one is 4.7 kilohm (R2, R9, R22, R24). The StarMax 4000 has R21, R24, R2 and R9 fitted: multiplier x5, giving 200 MHz on the 40 MHz bus. All nine rows of the table are consistent with bus clock times multiplier.

### 2.6 Open points

- The fitted resistors of J33 on a 4400 could not be read. Predictions: R375 instead of R374 on a 4400/200, and a different S4 on a 4400/160 (Gestalt 514 versus 515).
- A "604" cannot run at 200 MHz; the part is almost certainly a 604e. Check the marking on the chip.
- The UMAX Aegis photo has not been examined in detail.

## 3. System Enablers 826 and 827

Both Enablers contain the same resources. Their `gusd` and `gbly` lists cover the same Gestalt IDs: 511 and 514 to 519. The Enabler therefore does not tell a 4400/160 from a 4400/200 by ID. Version 827 is an incremental revision of 826: a longer patch (`gpch` 657: 764 bytes instead of 466, with calls to traps A9C9 and A098 not yet identified), a larger `ndrv` 505 (probably a video driver), and small differences in a few other resources.

## 4. What the ROM shows

- **MotherBoardHAL** is a 702-byte module. It reads `mach` through Gestalt, then picks an interrupt-tree library. Every ID of this family, 519 included, selects InterruptTreeOHare.
- A 68k lookup table maps IDs 508, 510, 511 and 514 to 519 to the same hardware record. The record holds I/O base addresses, including 0xF3000000 for O'Hare. For the hardware, these IDs form a single class.
- A cluster of small PowerPC functions around ROM+0x189E00 that load 0x202, 0x203 and so on turned out to be dispatch selectors, not machine IDs.

## 5. Ghidra exports: accesses to 0xF2, 0xF3 and 0xF8 ranges

### 5.1 Accesses not related to the straps

| Where | Registers | Probable role |
| --- | --- | --- |
| HWInit | 0xF3013020, 0xF3013030 | Channel A of the SCC serial controller: debug string sent byte by byte |
| ExceptionTable | 0xF3014000, 0xF3014010, 0xF3014020 | AWACS sound chip: codec revision read, codec programming |
| OpenFW, ExceptionTable | 0xF3008804 | DBDMA channel status (bit 0x400, active) |
| ExceptionTable | 0xFFE00010, 0xFFE40010 | Virtual ROM window described by Configfile-1 |

### 5.2 The 68k detection routine (ROM+0xE9DE) and the code 0x3033

The routine returns a hardware-class code in D0 (0x3020 to 0x3025, 0x3030 to 0x3037, 0x0BE0, 0x3033). At ROM+0xEE6A, `cmpi.b #$39,(0xF8000000)` splits two families:

- byte equals 0x39: PCI probe through the pair 0xF2800000 / 0xF2C00000. The long 0x6B100700 read back matches, in PCI little-endian order, vendor 0x106B and device 0x0007 (Apple O'Hare). The branch returns 0x3033 when O'Hare is recognized, otherwise 0x3020 to 0x3022;
- byte differs from 0x39: an identifier long read at 0xF8000000 leads to codes 0x3023 to 0x3037 and 0x0BE0.

The list of nine hardware records the routine then searches (at ROM+0x12B30, field +0x58) holds 3023, 3024, 3030, 3031, 0BE0, 3032, 3034, 3036 and 3037. It contains neither 0x3033 nor 0x3020 to 0x3022. Statically, the end of the table leads to a loop on itself (ROM+0xEA58). This is not necessarily a defect: the absent codes belong to the other family, and the other callers (ROM+0xCC108 and 0xCF988) converge on the same main table. Which family a 4400 follows at boot is not established.

### 5.3 Hypotheses on J16 and J33

**J16 may feed the ID register at 0xF3000034.** The 68k code reads this byte, shifts it right by 4, masks 0x0F and accepts only 1 to 14. J16 has four groups, exactly one nibble. DingusPPC calls this register "IDs register" and a 68kmla thread describes it as a CPU\_ID/BoxID wired to O'Hare. The numeric values depend on polarity and bit order, which are unknown. ExceptionTable also tests bit 0x20 of 0xF3000035 (ROM+0x3031AC): if clear, it sets bit 0x40 in a configuration value selected by 0x850. The hardware meaning of these bits is unconfirmed.

**J33 may reach the firmware through U43 at 0xF301A000.** See section 6.

## 6. The board register at 0xF301A000 and Open Firmware

### 6.1 Readers of the register

- The PowerPC code (ExceptionTable ROM+0x3033D0) and the 68k code (ROM+0xEF84) test the same bit of byte F301A001: bit 6 (0x40). When bit 6 is clear, the PowerPC code writes 0x00B6F76A to the O'Hare feature control register (0xF3000038).
- In the 68k code, with bit 2 set, bit 6 set leads to the internal code 0x3031 or 0x3034 depending on bit 3.
- HWInit also reads the register (ROM+0x3203D8, byte-swapped halfword load, mask 0x8000), which tests bit 7 of F301A001.
- The Open Firmware Forth source contains the literal 0xF301A000 twice, at ROM+0x340C5E (followed by the mask 0x4000) and at ROM+0x344128 (mask 0x3FF). Its operators are not decoded yet.

Bits of F301A001 seen so far:

| Bit | Used by |
| --- | --- |
| 2 | 68k: class 0x0BE0 or others |
| 3 | 68k: 0x3031 or 0x3034; long test selecting 0x3021 or 0x3022 |
| 4 | 68k |
| 6 | 68k, PowerPC, probably Open Firmware (mask 0x4000) |
| 7 | HWInit |

Five bits out of eight are used. J33 has six straps and the 74LCX244 has eight inputs, which is consistent with J33 reaching the register through U43. No wiring proves it yet.

### 6.2 What forum posts say

A tinkerdifferent post states that Open Firmware 2.0.2 for the PM 4400 and 7220 chooses between an `MFMfloppy` and a `swim3` device according to a board register at offset 0x1A000 of O'Hare, and that only swim3 has an Open Firmware driver. The classic Mac OS driver is named `.MFMFloppy` in every case. A 68kmla post by joevt lists the feature control bits: bits 26 to 31, including USE\_MFDC (bit 27, 0x08000000), exist only on Heathrow and Paddington. On Tanzania the MFM controller is external (SMC FDC37C78): the Open Firmware nodes are `swim3` with reg 0x15000 and `MFMfloppy` with reg 0x40000, both with DMA channel 0x8100.

### 6.3 Reading of the bit 6 hypothesis

Decoded with joevt's table, the value 0x00B6F76A has FLOPPY\_EN (bit 4), SWIM\_CELL\_EN (bit 11) and NOT\_SWIM3\_CLONEFLOPPY (bit 19) at zero, while IOBUS, SCC, SCSI, sound and IDE cells are enabled. Possible reading: bit 6 of F301A001 clear means MFM floppy (the ROM turns the SWIM3 cell off and requests clone floppy mode); bit 6 set means GCR floppy (the ROM skips the write and leaves the SWIM3 active). This is a hypothesis. It matches the forum post and the Gestalt table, which separates MFM variants (511, 516, 518, 519) from GCR variants (514, 517), and the 4400, which is GCR according to its Developer Note.

## 7. Tests that do not need the board opened

- **Status call 10 of the floppy driver** (LPX-40 Developer Note, page 79). It exists only in drivers that handle MFM disks. `csParam+0` gives the drive type (0 GCR 400K/800K, -1 SuperDrive MFM/GCR), `csParam+1` the disk format (0 GCR, -1 MFM), `csParam+2` the MFM capacity, and `csParam+3` the controller: 0 IWM, -1 SWIM, -2 SWIM2, -3 NewAge FDC, -4 SWIM3, -5 Intel FDC37C78. With the hypothesis above, an MFM machine should answer -5 and a GCR machine -4. A 4400 may also return `controlErr` (-17), which is information too. Call it on ioRefNum -5 on both machines and compare with J33.
- **Open Firmware** (Cmd-Option-O-F at boot): `devalias`, then `dev /bandit/ohare` followed by `ls`, should show a `swim3` or `MFMfloppy` node depending on the machine. Reading the register with `f301a000 rw@ u.` should be tried with care: it is not known whether the word exists in this dictionary or how it handles byte order. No equivalent of the Heathrow word `hrfeaturecontrol@` is known for O'Hare.
- **Comparison**: the same tests on an MFM and a GCR machine; only one strap of J33 should change, where the bit 6 hypothesis predicts it.
- Do not read or write hardware addresses blindly on a real machine: some registers have side effects.

## 8. Corrections made along the way

1. An early statement that a Tanzania takes the short 0x3033 path and reads no straps was premature.
2. The register at 0xF3000034 was first read as a media-bay register (its Linux name on Heathrow). DingusPPC and the 68kmla thread name it an ID register, which fits this board better.
3. The polarity of bit 6 was first inferred backwards, from bit 27 (USE\_MFDC), which does not exist on O'Hare. Section 6.3 gives the current reading.

## 9. Next steps

1. Decode the Forth operators around ROM+0x340C5E and ROM+0x344128.
2. Follow in Ghidra the context of 0xF3000035 (ROM+0x3031AC) and the HWInit read of 0xF301A000 (ROM+0x3203D8).
3. Check whether any of the nine hardware records, or the tables used by the callers at ROM+0xCC108 and 0xCF988, relate to Gestalt IDs 511 to 519.
4. On the board: trace U43 inputs back to the middle pins of J33 and its outputs to the data bus; measure the levels at J3, J16 and J33; photograph these blocks on a 4400/200.
5. Run the tests of section 7 on one MFM and one GCR machine.
