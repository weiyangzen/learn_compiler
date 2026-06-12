# Research: sources/linux/drivers/media/i2c/saa711x_regs.h

## Purpose

`saa711x_regs.h` is the shared register definition header for the SAA711x analog video decoder family driver. It names the decoder frontend, decoder core, component processing, audio clock generator, VBI slicer, scaler task A/B, PLL, pulse-generator, and SAA7113 bitfield registers used by `saa7115.c`.

## Important APIs/Data Structures

- `R_00_CHIP_VERSION` through `R_1F_STATUS_BYTE_2_VD_DEC` cover the core video decoder frontend, luma/chroma controls, status bytes, and real-time signal controls.
- `R_23_*` through `R_2F_*` cover component-processing and interrupt-mask registers.
- `R_30_AUD_MAST_CLK_CYCLES_PER_FIELD`, `R_34_AUD_MAST_CLK_NOMINAL_INC`, and adjacent clock ratio/setup defines support the audio clock generator programming path.
- `R_40_SLICER_CNTL_1`, `R_41_LCR_BASE`, `R_58_*` through `R_62_*` define the sliced VBI data slicer programming area.
- `R_80_*` through `R_FF_*` define global X/I-port/scaler control, task A windows/scaling, task B windows/scaling, PLL2, and pulse-generator registers.
- SAA7113 bit masks and offsets provide platform-data override targets for HTC, FSEL, AUFD, VRLN, OFTS, RTS0, RTS1, and ADLSB.
- A disabled `#if 0` block sketches `struct saa711x_reg_descr` and a human-readable register descriptor table for possible debug use.

## Control Flow

This header has no runtime control flow. Its constants are included by `saa7115.c`, where they are consumed by model-specific initialization arrays, guarded register writes, standard switching, scaling, VBI setup, audio clock programming, platform-data overrides, debug register reads/writes, and status reporting.

The disabled descriptor table shows intended grouping and register widths but is not compiled. It documents which registers are single-byte versus multi-byte ranges and provides names for many register blocks.

## Dependencies

- The header assumes the including C file provides fixed-width integer types such as `u8`.
- It has no standalone include guards in the displayed source and is intended for direct inclusion by the local SAA711x driver implementation.
- Register names correspond to Philips/NXP SAA711x datasheet blocks and the shared model logic in `saa7115.c`.

## Integration Points

- Directly integrated by `sources/linux/drivers/media/i2c/saa7115.c`.
- Constants are used as stable symbolic names in register tables and V4L2 operation implementations.
- SAA7113 masks are used with `<media/i2c/saa7115.h>` platform data to alter clone/board-specific register bits without hardcoding numeric masks in the driver.

## Risks

- Because this header is effectively a hardware contract, incorrect numeric values can silently misprogram analog decoder hardware.
- The disabled descriptor table references names such as `R_41_LCR` that differ from the active `R_41_LCR_BASE`, so enabling it would require maintenance.
- There is no include guard; multiple inclusion in a larger translation unit could cause duplicate definitions if the disabled structs were ever enabled.
- Some comments preserve historical typos or datasheet wording, so developers should verify against the active driver use before treating the header as complete documentation.

## Test/Build Signals

- Build coverage comes through compiling `saa7115.c`; this header does not produce a separate object.
- Symbol use can be checked by ensuring register constants used in init tables and code compile without undeclared identifiers.
- Static review should verify SAA7113 masks align with shifts and are used only after clearing the corresponding bit ranges.
- If the debug descriptor block is ever enabled, it needs compile coverage for duplicate definitions, missing symbols, and register-count correctness.
