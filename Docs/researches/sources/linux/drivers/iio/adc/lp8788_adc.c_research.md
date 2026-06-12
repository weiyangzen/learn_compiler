# Research: sources/linux/drivers/iio/adc/lp8788_adc.c

## Purpose
This platform driver exposes the TI LP8788 MFD ADC through IIO. It provides raw and scaled readings for battery, charger, current, temperature, VDD, coin cell, and auxiliary ADC inputs.

## Important APIs and Data Structures
`struct lp8788_adc` stores the parent `struct lp8788`, selected IIO map, and a mutex. `lp8788_scale` contains per-channel fixed micro-scale values. `lp8788_adc_channels` declares all LPADC channels with IIO voltage, current, or temperature types. `lp8788_default_iio_maps` connects selected channels to the LP8788 charger consumer.

## Control Flow
Probe obtains the parent MFD state, allocates the IIO device, registers either platform-provided or default IIO maps, initializes the lock, and registers IIO. Raw reads call `lp8788_get_adc_result()`, which writes channel/start bits to `LP8788_ADC_CONF`, polls `LP8788_ADC_DONE` up to five times with short sleeps, reads two raw bytes, and assembles the 12-bit result. Scale reads return the per-channel fixed scale as integer plus micro.

## Dependencies
The driver depends on the LP8788 MFD API for register reads and writes, platform device integration, IIO maps, mutexes, and direct-mode IIO.

## Integration Points
The platform driver name is `LP8788_DEV_ADC`, with module alias `platform:lp8788-adc`. It integrates with charger code through default or platform data IIO maps.

## Risks
Conversion polling only checks five short intervals and does not explicitly treat "done never set" as timeout before reading raw bytes. Scale constants are hardcoded. All register sequences are serialized with one mutex because the ADC configuration register is shared.

## Test and Build Signals
Build requires LP8788 MFD headers and IIO map support. Runtime validation should check map registration, raw reads for all channel IDs, scale outputs matching `lp8788_scale`, and no I/O errors from parent register accesses.
