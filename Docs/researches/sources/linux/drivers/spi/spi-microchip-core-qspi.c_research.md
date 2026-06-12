# Research: sources/linux/drivers/spi/spi-microchip-core-qspi.c

## Purpose
`spi-microchip-core-qspi.c` implements the Microchip FPGA coreQSPI controller, including both generic SPI transfers and optimized `spi-mem` operations for SPI flash-style commands with single/dual/quad bus widths.

## Important APIs/data structures
- `struct mchp_coreqspi` holds MMIO registers, clock, completion, operation mutex, current TX/RX buffers, IRQ, and byte counters.
- `mchp_coreqspi_mem_ops` supplies `adjust_op_size`, `supports_op`, and `exec_op`.
- `mchp_coreqspi_mem_caps` advertises per-operation frequency support.
- SPI callbacks include setup, set_cs, prepare/unprepare_message, and transfer_one.

## Control flow
Probe allocates a host, maps registers, enables the clock, initializes completion and mutex, requests a shared IRQ, reads `num-cs`, configures SPI/mem capabilities, enables master/controller bits, puts CS into software direct-access mode, and registers the controller. `spi-mem` execution locks the operation mutex, waits for hardware ready, configures clock and bus mode, programs frame counts and dummy cycles, asserts CS, writes opcode/address/data or prepares RX, enables interrupts, waits for RXDONE completion, then deasserts CS and disables interrupts. Generic messages use prepare to compute total/cmd bytes and dual/quad mode, transfer_one to write, read, or write-read FIFO data, and unprepare to delay and unlock.

## Dependencies
The driver depends on platform/OF, clocks, shared IRQs, completions, mutexes, SPI core, and SPI memory framework. Source-visible module wiring uses `module_platform_driver(mchp_coreqspi_driver)` and `MODULE_DEVICE_TABLE(of, mchp_coreqspi_of_match)`.

## Integration points
The OF compatible is `microchip,coreqspi-rtl-v2`. It exposes `SPI_CPOL`, `SPI_CPHA`, `SPI_RX_DUAL`, `SPI_RX_QUAD`, `SPI_TX_DUAL`, `SPI_TX_QUAD`, GPIO descriptors, and controller-native `spi_mem` hooks.

## Risks
FIFO access uses busy-wait loops without explicit timeouts inside read/write helpers, relying on overall operation readiness and completion. Generic-message locking spans prepare to unprepare with a required unexplained 750 us delay. `MAX_DATA_CMD_LEN` limits spi-mem data phases to 256 bytes. Dual/quad write support is restricted for some command/address modes.

## Test/build signals
Source-level build signals include the platform-driver declaration, OF table export, `spi_controller_mem_ops`, and module metadata. Runtime validation should include SPI NOR/NAND `spi-mem` reads/writes, dual/quad read support, generic SPI transfers, IRQ completion, timeout handling, and CS GPIO versus native CS behavior.
