# Research: sources/linux/drivers/spi/spi-altera-core.c

## Purpose
This file is the shared transfer engine for Altera SPI controllers. It provides register access, chip-select control, PIO/IRQ-driven full-duplex transfers, and exported initialization/IRQ helpers used by platform and DFL wrapper drivers.

## Important APIs/Data Structures
- Register constants define RX/TX data, status, control, and target-select offsets.
- `struct altera_spi` comes from `linux/spi/altera.h` and carries regmap, offset, IRQ, buffers, transfer counters, and interrupt-mask state.
- `altera_spi_init_host()` sets `transfer_one` and `set_cs`, clears hardware state, and flushes stale RX data.
- `altera_spi_irq()` is exported for wrappers that have a hardware IRQ.

## Control Flow
`altera_spi_txrx()` initializes per-transfer state and computes words from `bits_per_word`. With an IRQ, it enables receive-ready interrupts, writes the first word, and completes asynchronously from `altera_spi_irq()`. Without an IRQ, it polls status until receive-ready, reads each word, and finalizes the transfer. Chip select writes target-select first and toggles the SSO control bit.

## Dependencies
The core uses `regmap` for register I/O, the SPI controller API, and optional IRQ handling through the wrapper. It depends on `linux/spi/altera.h` for private state shared with wrappers.

## Integration Points
`spi-altera-platform.c` and `spi-altera-dfl.c` allocate a SPI controller, initialize `struct altera_spi`, then call `altera_spi_init_host()`. The platform wrapper can also pass `altera_spi_irq()` to `devm_request_irq()`.

## Risks
Transfer packing supports 1, 2, and 4 byte words based on `bits_per_word`; unusual word sizes depend on wrapper masks preventing unsupported values. Polling mode busy-waits indefinitely until RX ready, so broken hardware can hang transfer progress. Register I/O errors are logged but not propagated through all call sites.

## Test/Build Signals
The file exports two GPL symbols and must build before wrappers that select `SPI_ALTERA_CORE`. Runtime testing should cover polling mode, IRQ mode, chip-select assertion/deassertion, and 8/16-bit word transfers. The strongest failure signals are missing `spi_finalize_current_transfer()` callbacks or repeated regmap read/write errors.
