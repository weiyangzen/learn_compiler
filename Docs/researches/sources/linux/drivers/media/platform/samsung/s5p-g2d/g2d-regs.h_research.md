# Research: sources/linux/drivers/media/platform/samsung/s5p-g2d/g2d-regs.h

## Purpose
This header defines the G2D hardware register map and encoding constants used by `g2d-hw.c` and `g2d.c`.

## Important APIs/Data Structures
Important macro groups include general registers (`SOFT_RESET_REG`, `INTEN_REG`, `INTC_PEND_REG`), BitBLT command/start registers, source/destination geometry and color registers, pattern/mask/clipping/color-key registers, color mode encoders (`ORDER_*`, `MODE_*`, `COLOR_MODE()`), ROP values, hardware limits, defaults, and command bits such as `CMD_V3_ENABLE_STRETCH`.

## Control Flow
The header contains no executable flow. It supplies constants to hardware helper functions that run during mem2mem job execution and interrupt handling.

## Dependencies
It has no explicit includes in the file itself and is consumed after `g2d.h` in implementation files. It assumes 32-bit MMIO registers and field meanings matching S5P/Exynos G2D revisions.

## Integration Points
`g2d.c` uses limits/defaults during format negotiation, while `g2d-hw.c` uses offsets and encodings to write hardware state.

## Risks
The register file includes more constants than the current driver uses; future feature additions must distinguish implemented behavior from merely defined registers. `MAX_WIDTH` and `MAX_HEIGHT` bound userspace formats but do not by themselves protect every register field width.

## Test/Build Signals
Build validation comes from compiling `g2d.c` and `g2d-hw.c`. Runtime validation is correct BitBLT output, especially format encoding, crop coordinates, scaling, and interrupt acknowledgement.
