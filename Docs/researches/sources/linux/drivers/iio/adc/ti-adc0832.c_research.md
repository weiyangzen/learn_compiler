# Research: sources/linux/drivers/iio/adc/ti-adc0832.c

## Purpose
This file implements an SPI IIO driver for TI ADC0831/ADC0832/ADC0834/ADC0838 8-bit ADCs. It supports single-ended and differential channels according to model, regulator-derived scale, and triggered buffered capture.

## Important APIs/Data Structures
- `struct adc0832` holds SPI device, reference regulator, mutex, mux bit width, aligned scan buffer, and SPI TX/RX buffers.
- Static channel tables define model-specific single-ended and differential scan layouts.
- `adc0832_adc_conversion()` builds the start/single-ended/odd/select command bits based on channel and model mux width.
- `adc0831_adc_conversion()` handles the muxless ADC0831 read format.
- `adc0832_read_raw()` and `adc0832_trigger_handler()` provide direct and buffered reads.

## Control Flow
Probe allocates state, initializes mutex, chooses channel table and mux width from `spi_device_id.driver_data`, enables `vref` with devm cleanup, sets up a triggered buffer, and registers the IIO device.

Direct raw reads lock the device, perform one SPI conversion for the requested channel/differential mode, unlock, and return the byte value. Triggered reads iterate active scan channels under the same lock, perform one conversion per channel, store bytes in the aligned buffer, and push one timestamped scan.

## Dependencies
- Uses SPI synchronous transfers, regulator API, mutexes, IIO channel metadata, and IIO triggered buffers.
- OF compatibles are present but the model selection relies on the SPI ID table data.

## Integration Points
- Device IDs `adc0831`, `adc0832`, `adc0834`, and `adc0838` select channel count and mux command width.
- The `vref` regulator provides scale as `vref_mV / 2^8`.

## Risks
- Command construction is tightly tied to TI serial protocol bit timing; mux-bit mistakes affect all non-ADC0831 variants.
- Buffer push uses `sizeof(adc->data)` even if fewer channels are enabled, though the comment notes the buffer may be shorter in concept.
- Probe has no default case initialization for unknown model beyond returning `-EINVAL`, so ID table consistency is critical.

## Test/Build Signals
- Runtime tests should cover each model, single-ended and differential reads, triggered one-channel and multi-channel scans, scale reads, and operation with a missing or disabled `vref`.
