# Research: sources/linux/drivers/spi/spi-sn-f-ospi.c

## Purpose
Implements the Socionext F_OSPI SPI-memory host controller. It executes `spi_mem_op` transactions in indirect mode for SPI NOR/NAND-style devices with single, dual, quad, or octal bus widths, per-operation frequency selection, and optional direct chip-select support.

## Important APIs/data structures
`struct f_ospi` holds the MMIO base, device, clock, and mutex protecting controller configuration. The driver exposes `struct spi_controller_mem_ops` through `f_ospi_mem_ops`: `adjust_op_size`, `supports_op`, and `exec_op`. Helpers configure the controller clock, protocol phases, dummy cycles, IRQ status masks, indirect transfer start/stop, and byte-wise data access through `OSPI_DAT`.

## Control flow
Probe allocates a SPI host controller, advertises dual/quad/octal RX/TX and modes 0/1, reads optional `num-cs`, maps registers, enables the clock, initializes the mutex, disables boot mode and IRQ outputs, and registers the controller. `supports_op` rejects too many dummy cycles, addresses wider than four bytes, and unsupported bus widths before delegating to `spi_mem_default_supports_op()`. `exec_op` dispatches data-in operations to `f_ospi_indir_read()` and data-out or no-data operations to `f_ospi_indir_write()`. Each indirect operation locks the mutex, disables the internal clock for reconfiguration, programs clock divisor, selected CS, protocol widths, address, opcode, dummy cycles, data size, and IRQ status enables, restarts the internal clock, starts transfer, moves one byte per ready interrupt/status bit, waits for chip-select transfer complete, clears flags, and resets read FIFO when needed.

## Dependencies
Depends on SPI memory APIs, platform probing, OF, clocks, MMIO polling via `readl_poll_timeout()`, bitfield helpers, and mutex serialization. It does not request a Linux IRQ; the controller IRQ registers are polled as status bits.

## Integration points
Binds to `socionext,f-ospi`, registers as a SPI memory controller with `per_op_freq` support, and serves SPI NOR/NAND clients through the `spi-mem` framework. Device-tree `num-cs` is accepted up to the hardware maximum of four.

## Risks
Data movement is byte-at-a-time through `OSPI_DAT`, so large operations rely on `adjust_op_size()` limiting each transfer to the 2048-byte hardware data-size range and may be slower than DMA-capable controllers. Clock divisor selection only supports /1, /2, /4, and /8, warning and clamping when requested frequency is outside range. The code writes `OSPI_DAT_SIZE_INDIR` differently depending on data length modulo four, so off-by-one or hardware interpretation mistakes can affect exact-length transfers.

## Test/build signals
Build signals include `CONFIG_SPI_MEM`, OF platform support, and common clock APIs. Runtime validation should include SPI NOR read ID, status polling, page program, reads across `OSPI_DAT_SIZE_MAX` boundaries, each supported bus width, multiple chip selects, and frequency requests that exercise divider clamping.
