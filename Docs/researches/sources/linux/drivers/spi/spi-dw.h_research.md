# Research: sources/linux/drivers/spi/spi-dw.h

## Purpose
`spi-dw.h` is the shared private interface for the DesignWare SPI driver family. It defines hardware register offsets, bit fields, controller capabilities, core state, DMA callback contracts, register access helpers, and exported functions used by MMIO, PCI, DMA, and common DW SPI core files.

## Important APIs/Data Structures
`struct dw_spi` is the central controller state. It stores the SPI controller pointer, IP/version/capability fields, register mapping, physical address, IRQ, FIFO and data-frame configuration, chip-select callback, current transfer buffers, memory-operation state, DMA channels and burst settings, completions, and debugfs state. `struct dw_spi_cfg` describes per-transfer hardware mode, data frame size, transfer mode, receive count, and frequency. `struct dw_spi_dma_ops` defines the DMA backend contract. The header also declares `dw_spi_add_controller()`, `dw_spi_remove_controller()`, suspend/resume helpers, chip-select handling, configuration update, and optional DMA setup helpers.

## Control Flow
The header itself has no runtime flow, but its inline helpers are on the hot path. `dw_readl()` and `dw_writel()` use raw 32-bit MMIO access for controller registers. `dw_read_io_reg()` and `dw_write_io_reg()` select 16-bit or 32-bit data-register access based on `reg_io_width`. Interrupt mask helpers read-modify-write `DW_SPI_IMR`. `dw_spi_reset_chip()` disables the controller, masks interrupts, clears interrupt status, clears chip select, and re-enables the controller. `dw_spi_shutdown_chip()` disables the controller and baud clock.

## Dependencies
The header depends on Linux bit helpers, completion, debugfs, IRQ types, I/O accessors, scatterlists, `spi-mem`, and bitfield helpers. DMA declarations are conditional on `CONFIG_SPI_DW_DMA`.

## Integration Points
All DW-specific implementation files include this header. Platform glue fills hardware resources in `struct dw_spi`, optional DMA code fills `dma_ops`, and the common core consumes the register definitions and helper callbacks. `MODULE_IMPORT_NS("SPI_DW_CORE")` users depend on the symbols declared here.

## Risks
The register definitions cover both APB SSI and HSSI variants, and several bit fields differ between them. Incorrect IP/version/capability setup can make the common core program the wrong bit layout. `__raw_readl()` and `__raw_writel()` deliberately avoid byte swapping; platforms must supply correct endianness assumptions. `reg_io_width` only supports 2- and 4-byte data-register access in helpers.

## Test/Build Signals
Header correctness is signaled by successful builds of all DW SPI variants with and without `CONFIG_SPI_DW_DMA` and `CONFIG_DEBUG_FS`. Runtime signals are indirect: valid register programming, working chip select, no interrupt storms after reset, and successful SPI memory operations using `DW_SPI_BUF_SIZE`.
