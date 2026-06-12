# Research: sources/linux/arch/arm/mach-omap2/omap54xx.h

## Purpose
Defines physical base addresses for OMAP54xx and DRA7xx bus windows and core management blocks used by early init and low-level platform code.

## Important APIs/Data Structures
- OMAP54xx bases for `L4`, `L4_WK`, `L4_PER`, `L3`, 32k sync timer, CM core, PRM, PRCM_MPU, SCM, CTRL, and SAR RAM.
- DRA7-specific bases for L3 main, L4 peripheral/config windows, wakeup window, CM core AON, CTRL, and TAP.

## Control Flow
Header only. It supplies physical coordinates for mapping and register-base initialization.

## Dependencies
- None local.

## Integration Points
- `iomap.h` and `io.c` use these constants heavily.
- DRA7 TAP base is consumed by revision detection setup in `io.c`.
- OMAP54xx SAR and PRCM_MPU bases feed low-power and SMP code.

## Risks
- OMAP54xx and DRA7xx share the file, so edits must preserve both families' contracts.
- The include guard trailer comment appears malformed (`OMAP555554XX_H`), which is harmless to compilation but a signal of aging maintenance.

## Test/Build Signals
- Header-only with indirect validation through mapping, revision detection, and PM bring-up.
