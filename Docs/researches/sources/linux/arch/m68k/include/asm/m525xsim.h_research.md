# Research: sources/linux/arch/m68k/include/asm/m525xsim.h

## Purpose
Captures the ColdFire 5249/5251/5253 integration-module layout, including a secondary MBAR region, standard peripherals, GPIO, and board-bootstrap assembly for some configurations.

## Important APIs/Data Structures
- Defines primary SIM addresses, `MCF_MBAR2`, secondary interrupt-controller registers, DMA/UART/QSPI/I2C base addresses, GPIO and IDE configuration registers, and IRQ constants including `MCFINTC2_VECBASE`.
- Contains assembler-only `m5249c3_setup` bootstrap logic for the `CONFIG_M5249C3` board.

## Control Flow
- Most of the file is declarative register metadata.
- In assembler builds, the `m5249c3_setup` macro programs MBARs, interrupt vector base, chip select state, and PLL settings before C runtime setup.

## Dependencies
- Includes `asm/m52xxacr.h`.
- Sensitive to `CONFIG_M5249`, `CONFIG_M5249C3`, and `CONFIG_CLOCK_FREQ`.

## Integration Points
- Supports board-init code, interrupt setup, DMA, serial, QSPI, I2C, GPIO, and IDE-capable platform logic.
- The assembler macro integrates directly into early boot assembly for affected boards.

## Risks
- This header blends silicon-wide register definitions with board-specific early init, increasing maintenance coupling.
- The second interrupt controller and MBAR2 region create more opportunities for mismatched vector bases or unmapped registers.

## Test/Build Signals
- Build signals include successful assembly of `m5249c3_setup` and compilation of M525x support.
- Runtime checks should verify early boot setup on M5249C3, secondary interrupt delivery, and correct peripheral accessibility in both MBAR regions.
