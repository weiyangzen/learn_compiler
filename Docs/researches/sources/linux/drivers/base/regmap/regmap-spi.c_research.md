# Research: sources/linux/drivers/base/regmap/regmap-spi.c

## Purpose

This file provides the standard SPI regmap transport, including synchronous writes, optional gathered writes, asynchronous writes, reads, and runtime sizing of raw transfer limits based on controller capabilities.

## Important APIs and Data Structures

- `struct regmap_async_spi`: SPI-specific wrapper around `struct regmap_async`.
- Accessors:
  - `regmap_spi_write()`
  - `regmap_spi_gather_write()`
  - `regmap_spi_async_write()`
  - `regmap_spi_async_alloc()`
  - `regmap_spi_read()`
  - `regmap_spi_complete()`
- Bus selector: `regmap_get_spi_bus()`
- Bus descriptor: `regmap_spi`
- Public initializers:
  - `__regmap_init_spi()`
  - `__devm_regmap_init_spi()`

## Control Flow

The static bus definition uses:

- `spi_write()` for linearized writes
- `spi_sync()` over a two-transfer message for gathered writes
- `spi_async()` plus a `regmap_async_spi` wrapper for async writes
- `spi_write_then_read()` for register reads

The async path allocates a transport-specific wrapper, populates up to two transmit transfers, attaches a completion callback that forwards status into regmap core, and leaves ownership to regmap’s async framework.

Before creating a regmap, `regmap_get_spi_bus()` checks `spi_max_transfer_size()` and `spi_max_message_size()`. If the controller advertises a finite transfer limit, it clones the base bus definition, computes how many raw value bytes remain after reserving register and pad bytes inside a message, stores those as `max_raw_read` and `max_raw_write`, marks the bus as `free_on_exit`, and returns the clone. Otherwise it returns the static bus.

## Dependencies

- Linux SPI framework for synchronous, asynchronous, and message-based transfers.
- Regmap core async completion and bus abstractions.

## Integration Points

- Main backend for SPI client drivers using regmap.
- The bus defaults to big-endian register and value formatting and sets `read_flag_mask = 0x80`, matching common SPI register-map conventions.
- Dynamic transfer-limit cloning lets the same backend adapt to controller-specific maximum transfer sizes without burdening client drivers.

## Risks

- The default `read_flag_mask` and big-endian formatting are only conventions; drivers with different wire protocols must override config accordingly.
- Async support increases statefulness and depends on regmap core correctly managing `struct regmap_async` lifetimes.
- Transfer-size reduction accounts for register and pad bytes, so inaccurate config widths can reduce raw payload capacity or create off-by-one transport failures.

## Test and Build Signals

- No transport-specific tests live here.
- The implementation is conventional and thin, so most validation comes from widespread SPI regmap usage plus generic regmap semantic tests.
