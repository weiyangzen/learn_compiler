# Research: sources/linux/drivers/spi/spi-bitbang.c

## Purpose
This file provides reusable SPI host-controller utilities for polling and bitbanging drivers. It supplies default setup/cleanup, per-word buffer transfer loops for 8/16/32-bit words, SPI core queue callbacks, chip-select adaptation, and helper entry points to initialize, start, and stop a `struct spi_bitbang` controller.

## Important APIs/Data Structures
Exported APIs are `spi_bitbang_setup_transfer`, `spi_bitbang_setup`, `spi_bitbang_cleanup`, `spi_bitbang_init`, `spi_bitbang_start`, and `spi_bitbang_stop`. `struct spi_bitbang_cs` is private per-device controller state containing half-period timing, a selected word transfer callback, and a selected buffer transfer callback. The implementation consumes public `struct spi_bitbang` fields such as `ctlr`, `chipselect`, `txrx_word[]`, `txrx_bufs`, `setup_transfer`, `set_mosi_idle`, and `set_line_direction`.

## Control Flow
Setup allocates per-device controller state, selects the mode-specific `txrx_word` callback from the bitbang table, configures timing and word width, and optionally idles MOSI. `spi_bitbang_setup_transfer` chooses the 8, 16, or 32-bit buffer loop and computes half-period nanoseconds from transfer or device speed. The SPI core calls `spi_bitbang_transfer_one`, which updates transfer setup, calls the driver's buffer transfer function, converts short positive transfers to `-EREMOTEIO`, and finalizes the current transfer. `spi_bitbang_init` installs default controller callbacks and optional chip-select glue; `spi_bitbang_start` registers the controller, and `spi_bitbang_stop` unregisters it.

## Dependencies
The file depends on Linux module, workqueue, interrupt, delay, errno, platform, slab, spinlock, time, SPI core, and `<linux/spi/spi_bitbang.h>`. It relies on SPI core ownership of transfer queues and chip-select state.

## Integration Points
Simple hardware drivers allocate a SPI controller, fill a `struct spi_bitbang`, provide chip-select and per-word or per-transfer routines, then call `spi_bitbang_start`. GPIO descriptor controllers can avoid custom chip-select callbacks unless `SPI_CONTROLLER_GPIO_SS` is set. Three-wire transfers are converted into no-RX or no-TX flags before invoking per-word loops.

## Risks
The helper assumes per-word loops return exactly the requested transfer length; otherwise it reports remote I/O errors. Timing is derived from integer nanosecond calculations and rejects delays too large for `udelay`. Drivers must provide a valid `txrx_word` for every advertised mode. Chip-select polarity is inverted between SPI core semantics and old bitbang callback semantics, so custom `chipselect` implementations must follow `BITBANG_CS_ACTIVE`/`INACTIVE`.

## Test/Build Signals
Build signals include exported symbol resolution for bitbang client drivers and successful inclusion of `spi_bitbang.h`. Runtime signals include setup failure for unsupported word widths or modes, correct transfer completion for 8/16/32-bit paths, working three-wire direction switching, correct GPIO/custom chip-select behavior, and balanced controller references across start/stop.
