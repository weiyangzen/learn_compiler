# Research: sources/linux/drivers/usb/misc/sisusbvga/sisusb_tables.h

## Purpose
This header provides static mode, palette, timing, CRTC, reference-index, and pixel-clock tables for the sisusbvga SiS315 mode-setting code.

## Important APIs/data structures
The file defines palette arrays `SiS_MDA_DAC`, `SiS_CGA_DAC`, `SiS_EGA_DAC`, and `SiS_VGA_DAC`. It also defines structured tables `SiSUSB_SModeIDTable`, `SiSUSB_ModeResInfo`, `SiSUSB_StandTable`, `SiSUSB_EModeIDTable`, `SiSUSB_RefIndex`, `SiSUSB_CRT1Table`, and `SiSUSB_VCLKData`.

These arrays use the types declared in `sisusb_struct.h`, including `struct SiS_St`, `struct SiS_ModeResInfo`, `struct SiS_StandTable`, `struct SiS_Ext`, `struct SiS_Ext2`, `struct SiS_CRT1Table`, and `struct SiS_VCLKData`.

## Control flow
This file has no executable control flow. Runtime mode-setting code indexes these arrays by mode ID, reference index, resolution index, or clock index, then writes the contained values to SiS VGA/CRT registers through the driver transport.

## Dependencies
The table initializers depend on structure layouts from `sisusb_struct.h` and on mode/resolution constants such as `SIS_RI_640x480` being defined by the including implementation. The data is compiled into each translation unit that includes this header because the arrays are `static const`.

## Integration points
The main sisusbvga implementation uses these tables to support standard VGA text mode and many 8/16/32 bpp extended modes. `struct SiS_Private` can hold pointers to these arrays so mode-setting routines operate through a common table interface.

## Risks
Table values are hardware magic numbers; small edits can break specific modes, clocks, or monitor timings. Sentinel entries such as mode ID `0xff`, info flag `0xffff`, and zeroed custom clock entries must remain consistent with lookup code. Static const definitions in a header are safe for current single-driver inclusion but would duplicate storage if included by multiple C files.

## Test/build signals
Build signals include successful compilation of all initializers and resolution constants. Runtime signals include correct palette programming, successful standard and extended mode selection, stable timing at supported resolutions, correct VCLK programming, and graceful rejection when lookups reach sentinel entries.
