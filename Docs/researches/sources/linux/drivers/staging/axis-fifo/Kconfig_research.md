# Research: sources/linux/drivers/staging/axis-fifo/Kconfig

## Purpose
Declares the `XIL_AXIS_FIFO` tristate option for the Xilinx AXI-Stream FIFO IP core staging driver.

## Important APIs/Data Structures
`config XIL_AXIS_FIFO` depends on `OF && HAS_IOMEM` and describes support for memory-mapped AXI-Stream FIFO access without DMA.

## Control Flow
When selected as built-in or module, kbuild includes `axis-fifo.o` through the local Makefile.

## Dependencies
Requires Device Tree support and MMIO capability.

## Integration Points
Selected through top-level `STAGING`, then consumed by `drivers/staging/axis-fifo/Makefile`.

## Risks
The Kconfig text is broad; runtime still requires exact compatible strings, IRQ, registers, and 32-bit data width enforced in the C driver.

## Test/Build Signals
Configuration should expose `XIL_AXIS_FIFO` only when `OF` and `HAS_IOMEM` are available.
