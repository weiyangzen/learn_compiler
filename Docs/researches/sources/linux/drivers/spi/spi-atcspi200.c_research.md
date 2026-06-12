# Research: sources/linux/drivers/spi/spi-atcspi200.c

## Purpose
`spi-atcspi200.c` is a SPI memory-controller driver for Andes ATCSPI200-compatible hardware. It exposes `spi_mem` operations with polling or DMA data movement and supports quad mode for memory transactions.

## Important APIs and Data Structures
- `struct atcspi_dev` stores the SPI host, mutex, DMA completion, device, regmap, clock, DMA register address, clock rates, FIFO sizes, data-merge state, and DMA enable flag.
- `atcspi_mem_ops` implements `exec_op` and `adjust_op_size`.
- `atcspi_set_trans_ctl()` and `atcspi_set_trans_fmt()` translate `spi_mem_op` fields into controller transfer-control and transfer-format registers.
- `atcspi_xfer_data_poll()` moves data through `ATCSPI_DATA`; `atcspi_dma_trans()` maps a `spi_mem_op` data buffer and submits DMA.

## Control Flow
Probe allocates a host, initializes a regmap over the MMIO resource, enables the clock, fills controller limits, resets/configures the controller, registers the SPI controller, and then optionally requests DMA channels. Controller setup resets the SPI and FIFOs, initializes 8-bit CPOL/CPHA format defaults, reads FIFO sizes, and programs the SCLK divider.

For each `spi_mem` op, `exec_op` serializes with a mutex, prepares transfer format/control/address/command registers, moves data with DMA when enabled and the length meets `ATCSPI_DMA_THRESHOLD`, otherwise polls FIFO readiness per word, and finally waits for `ATCSPI_ACTIVE` to clear. `adjust_op_size` caps each data phase to 512 bytes and aligns large DMA transfers down to a 4-byte boundary. Data-merge mode is enabled for 4-byte-aligned operations so polling/DMA can use 32-bit data width.

## Dependencies
- SPI core `spi_mem` API, including `spi_controller_dma_map_mem_op_data()`.
- Regmap MMIO, DMAengine, clocks, completions, mutexes, and PM sleep helpers.
- OF compatibles `andestech,qilai-spi` and `andestech,ae350-spi`.

## Integration Points
- Built through `CONFIG_SPI_ATCSPI200` as `spi-atcspi200.o`.
- Registers one chip select and advertises `SPI_CPOL`, `SPI_CPHA`, `SPI_RX_QUAD`, and `SPI_TX_QUAD`.
- Operates only through `mem_ops`; it does not implement normal `transfer_one`.
- Optional DMA channel names are `rx` and `tx`, requested after controller registration.

## Risks
- DMA is enabled after `devm_spi_register_controller()`, so very early consumers could see PIO-only behavior until probe finishes.
- `adjust_op_size` can align a DMA-sized operation down to zero if future thresholds or sizes change unexpectedly; current threshold avoids this for normal large transfers.
- Polling data-merge casts buffers to `unsigned int *`, so alignment depends on SPI core/user buffers and architecture tolerance.
- Clock setup uses a fixed target `ATCSPI_MAX_SPEED_HZ` and does not expose per-operation speed selection.
- `exec_op` lacks a custom `supports_op`, so validation relies heavily on generic SPI memory support and controller assumptions.

## Test and Build Signals
- Build signal: `CONFIG_SPI_ATCSPI200` selects `spi-atcspi200.o`.
- Probe needs MMIO, clock, and optional DMA channels.
- Tests should cover 512-byte chunking, 4-byte-aligned DMA reads/writes, nonaligned polling transfers, command-only ops, read with dummy cycles, quad buswidth fields, suspend/resume reinitialization, and active-bit timeout handling.
