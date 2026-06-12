# Research: sources/linux/include/linux/spi/spi-mem.h

## Purpose
This header defines the SPI memory abstraction used by flash and similar memory devices that express operations as command/address/dummy/data phases instead of generic `spi_transfer` lists.

## Important APIs/data structures
Operation-construction macros include `SPI_MEM_OP_CMD`, DTR command/address/dummy/data variants, `SPI_MEM_OP_NO_ADDR`, `SPI_MEM_OP_NO_DUMMY`, `SPI_MEM_OP_DATA_IN`, `SPI_MEM_OP_DATA_OUT`, `SPI_MEM_OP_NO_DATA`, `SPI_MEM_OP_MAX_FREQ`, and `SPI_MEM_OP`. `struct spi_mem_op` describes command, address, dummy cycles, data direction/buffer, DTR/ECC/swap16 flags, bus widths, byte counts, and per-operation frequency. Direct mapping uses `spi_mem_dirmap_info` and `spi_mem_dirmap_desc`. `struct spi_mem` wraps the underlying `spi_device`; `struct spi_controller_mem_ops` defines controller-optimized memory callbacks; `struct spi_controller_mem_caps` advertises DTR/ECC/swap16/per-op-frequency support; `struct spi_mem_driver` wraps a `spi_driver`.

## Control flow
Memory drivers build a `spi_mem_op`, optionally adjust size/frequency, check support, and execute with `spi_mem_exec_op()`. Controllers may provide `mem_ops` to optimize support checks, execution, direct mapping, naming, and status polling. Direct mapping creation can fall back to a degraded path where reads/writes use ordinary operation execution. Driver registration uses `spi_mem_driver_register()` or `module_spi_mem_driver()`.

## Dependencies
It depends on `linux/spi/spi.h`, scatter-gather tables for DMA mapping helpers, module ownership, and `CONFIG_SPI_MEM` conditional support.

## Integration points
The header connects SPI NOR/NAND and other memory-class drivers to SPI controllers, especially QSPI/OSPI controllers with native memory transactions and memory-mapped windows.

## Risks
Operation fields must be self-consistent: byte counts must fit values, bus widths must be supported, buffers must be DMA-able when required, and DTR encodings must match device protocol. A duplicated `SPI_MEM_DTR_OP_RPT_ADDR` macro appears in the header and should be treated as the same definition rather than a separate API. Direct CPU access to direct mappings is discouraged because it can stall CPUs.

## Test/build signals
Build signals include `CONFIG_SPI_MEM` enabled and disabled coverage, with disabled DMA helpers returning unsupported values. Runtime signals include successful support checks, adjusted operation sizes, memory reads/writes, direct-map fallback, and status polling until mask/match or timeout.
