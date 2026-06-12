# Research: sources/linux/drivers/iio/dac/ti-dac7612.c

## Purpose
This file implements an SPI IIO output driver for the TI DAC7612 dual 12-bit serial DAC. It exposes two voltage output channels with cached raw values and a fixed scale.

## Important APIs and Data Structures
`struct dac7612` stores the SPI device, optional `ti,loaddacs` GPIO, two cached channel values, a mutex, and a DMA-aligned two-byte SPI buffer. `dac7612_cmd_single()` encodes the start bit, channel address, and 12-bit value, writes it over SPI, then pulses LOADDACS if controlled by the driver.

## Control Flow
Probe optionally acquires the LOADDACS GPIO, fills the IIO channel table and metadata, initializes the mutex, writes zero to both DAC channels, and registers the IIO device with devm cleanup. Raw reads return cached channel values. Raw writes reject non-raw masks, out-of-range values, nonzero `val2`, and no-op writes, then serialize the SPI write plus GPIO pulse.

## Dependencies
The driver depends on SPI, GPIO descriptors, and the IIO core. It uses `devm_gpiod_get_optional()` for the optional latch control and `devm_iio_device_register()` for registration.

## Integration Points
SPI IDs and OF compatibles identify `ti,dac7612`, `ti,dac7612u`, and `ti,dac7612ub`. Userspace sees two indexed voltage output raw attributes and a shared scale attribute. External hardware may pulse LOADDACS if the GPIO is absent.

## Risks
`dac7612_cmd_single()` updates the cache before the SPI write succeeds, so a failed write can leave software state ahead of hardware state. The fixed scale returns integer `1` rather than deriving a reference voltage. GPIO pulsing assumes active-high then low behavior from the descriptor configuration.

## Test/Build Signals
Build requires SPI, GPIO consumer, and IIO APIs. Runtime signals include optional GPIO acquisition, both channels initialized to zero, raw write range validation for 12 bits, and correct behavior with and without a LOADDACS GPIO.
