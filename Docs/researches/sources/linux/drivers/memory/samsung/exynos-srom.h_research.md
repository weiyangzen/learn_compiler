# Research: sources/linux/drivers/memory/samsung/exynos-srom.h

## Purpose
This header defines Exynos SROM controller register offsets and packed bit shifts used by `exynos-srom.c`.

## Important APIs and Data Structures
The header exports preprocessor definitions only. Register offsets include `EXYNOS_SROM_BW`, `EXYNOS_SROM_BC0` through `EXYNOS_SROM_BC5`. Packed `BW` fields define data width, address mode, wait enable, and byte enable shifts plus per-chip-select shifts. `BCx` timing fields define page mode and timing shifts for `TACP`, `TCAH`, `TCOH`, `TACC`, `TCOS`, and `TACS`.

## Control Flow
There is no runtime control flow. The SROM driver composes values using these shifts and writes them to MMIO registers.

## Dependencies
The file has no include dependencies. It uses a simple include guard and an identity `EXYNOS_SROMREG(x)` macro for offsets.

## Integration Points
`exynos-srom.c` uses this header to save register offsets, program the packed `BW` bank control field, and write bank timing registers. The definitions encode the device-tree property interpretation for `reg-io-width`, page mode, and `samsung,srom-timing`.

## Risks
The comments mention that one `BW` register holds packed settings for `NCS0` to `NCS3`, while constants also define shifts for `NCS4` and `NCS5`. Callers must know which banks the specific SoC supports. The header provides shifts but no masks for timing field widths, so call sites must supply values that fit.

## Test and Build Signals
Compile-time validation occurs when `exynos-srom.c` includes the header and uses every constant. Runtime validation is indirect: correct child bank timing should produce expected `BW` and `BCx` register values, and suspend/resume should save/restore offsets defined here.
