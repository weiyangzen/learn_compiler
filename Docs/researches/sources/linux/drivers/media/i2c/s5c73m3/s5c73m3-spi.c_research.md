# Research: sources/linux/drivers/media/i2c/s5c73m3/s5c73m3-spi.c

## Purpose

This file provides the S5C73M3 companion SPI transport used by the core driver for firmware loading and raw SPI transfers. It registers a small SPI driver from the I2C driver's state and stores the probed `spi_device` for later `s5c73m3_spi_write()` and `s5c73m3_spi_read()` calls.

## Important APIs/data structures

- `S5C73M3_SPI_DRV_NAME` names the companion SPI driver.
- `s5c73m3_spi_ids[]` matches OF compatible `samsung,s5c73m3`.
- `enum spi_direction` selects RX or TX transfer setup.
- `spi_xmit()` wraps `spi_message`, `spi_transfer`, and `spi_sync()`.
- `s5c73m3_spi_write()` sends a buffer in `tx_size` chunks, sends any remainder, and appends 32 zero padding bytes.
- `s5c73m3_spi_read()` receives a buffer in the same chunked style.
- `s5c73m3_register_spi_driver()` and `s5c73m3_unregister_spi_driver()` are called by the core I2C driver.

## Control flow

The core driver calls `s5c73m3_register_spi_driver(state)` during I2C probe. When a matching SPI device probes, `s5c73m3_spi_probe()` recovers the enclosing `struct s5c73m3` from the embedded `spi_driver`, sets `bits_per_word` to 32, runs `spi_setup()`, then stores `state->spi_dev` under the shared lock. Firmware loading in the core later calls `s5c73m3_spi_write()` to stream firmware data to the ISP.

## Dependencies

The file depends on the Linux SPI core, `s5c73m3.h`, the shared S5C73M3 state object, and the core driver's lock and logging subdev. It assumes the SPI device can be matched through device tree using the same compatible string.

## Integration points

- `s5c73m3-core.c` calls the exported register/unregister and transfer helpers.
- The SPI driver object is embedded in `struct s5c73m3`, so the probe function can locate shared state with `container_of(spi->dev.driver, struct s5c73m3, spidrv.driver)`.
- Firmware loading through `request_firmware()` in the core depends on `state->spi_dev` having been set by this file.

## Risks

- `state->spi_dev` can remain NULL if the SPI companion has not probed before firmware loading; `spi_xmit()` returns `-ENODEV` in that case.
- The embedded SPI driver pattern is unusual and tightly couples I2C probe lifetime with SPI registration.
- `bits_per_word = 32` must be supported by the SPI controller.
- Pointer arithmetic on `void *` is a compiler extension commonly accepted in kernel builds but still worth noting for portability.

## Test/build signals

Build should verify the SPI helper symbols link into the composite `s5c73m3.o`. Runtime validation should confirm companion SPI probe ordering, `spi_setup()` success with 32-bit words, firmware write chunking with a non-multiple of `tx_size`, NULL-SPI error handling, and cleanup through `spi_unregister_driver()` on I2C remove.
