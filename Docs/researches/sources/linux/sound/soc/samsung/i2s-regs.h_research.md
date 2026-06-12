# Research: sources/linux/sound/soc/samsung/i2s-regs.h

## Purpose
This header defines Samsung I2S register offsets and bit masks used by `i2s.c` and `idma.c`.

## Important APIs/data structures
Important offset macros include `I2SCON`, `I2SMOD`, `I2SFIC`, `I2SPSR`, `I2STXD`, `I2SRXD`, `I2SFICS`, `I2STXDS`, `I2SAHB`, `I2SSTR0`, `I2SSIZE`, `I2STRNCNT`, and `I2SLVL0ADDR`. Important bit groups cover controller active/pause/DMA status (`CON_*`), clock/format/data-length fields (`MOD_*`, `EXYNOS5420_*`, `EXYNOS7_*`), prescaler fields (`PSR_*`), FIFO flush/count (`FIC_*`, `FICS_*`), and internal DMA/AHB (`AHB_*`, `I2SSIZE_*`).

## Control flow
The header has no executable flow. The controller driver uses it to program clocks, formats, active state, FIFO flushes, and DAI delays; the IDMA driver uses it to configure internal DMA transfers and level interrupts.

## Dependencies
No external headers are included here. The macros are raw integer definitions consumed by drivers that already include Linux I/O and bit operations as needed.

## Integration points
`i2s.c` uses these definitions across startup, format setup, clock division, runtime PM, clock-provider registration, and trigger paths. `idma.c` uses the AHB and transfer-count registers for internal DMA.

## Risks
Several SoC revisions shift the same logical fields to different bit positions; `i2s.c` handles that through variant register tables. Incorrect use of a default macro instead of variant offsets can break Exynos5420/Exynos7 behavior. Raw macros provide no bounds checking.

## Test/build signals
Compilation of `i2s.c` and `idma.c` validates symbol availability. Runtime signals are correct I2S active state transitions, FIFO flushes, BCLK/RCLK ratios, delay reporting, and IDMA period interrupts.
