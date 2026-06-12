# Research: sources/linux/drivers/iio/adc/ti-ads124s08.c

## Purpose
This file implements an SPI IIO driver for the TI ADS124S06 and ADS124S08 ADC family. It exposes 6- or 12-channel voltage inputs, performs simple register/command-based raw conversions, supports optional reset GPIO, and provides triggered buffered scans.

## Important APIs/Data Structures
- `struct ads124s_chip_info` binds channel tables to ADS124S06 and ADS124S08 variants.
- `struct ads124s_private` stores chip info, optional reset GPIO, SPI device, mutex, aligned scan buffer, and DMA-aligned command/data buffer.
- `ads124s_write_cmd()` and `ads124s_write_reg()` are the basic SPI command helpers.
- `ads124s_reset()` toggles reset GPIO when present or sends the reset command.
- `ads124s_read()` sends `RDATA` and reads a 24-bit big-endian conversion result.
- `ads124s_read_raw()` selects input mux, starts conversion, reads once, stops conversion, and returns the raw sample.

## Control Flow
Probe allocates state, obtains optional reset GPIO, selects chip info from SPI ID data, fills IIO metadata, initializes the mutex, installs a triggered buffer, resets the device, and registers IIO.

Direct raw reads lock the device, write `ADS124S08_INPUT_MUX` to the requested channel, send start conversion, read data, send stop conversion, unlock, and return the integer sample. The triggered handler iterates active scan channels, repeats mux/start/read/stop for each, stores results in the aligned buffer, pushes one timestamped scan, and notifies the trigger.

## Dependencies
- Uses SPI transfers, GPIO descriptors, unaligned big-endian helpers, mutexes, IIO core, and IIO triggered buffers.

## Integration Points
- SPI IDs and OF compatibles distinguish `ads124s06` and `ads124s08`.
- Optional reset GPIO is named `reset`; absence falls back to the SPI reset command.

## Risks
- Channel mux programming writes only the channel number, while register definitions include positive-mux shift and AINCOM constants; this simple mapping should be verified against hardware expectations.
- Raw reads do not wait for a DRDY signal or documented conversion delay after `START_CONV`; correctness depends on default timing or prior conversion state.
- Triggered handler does not take `priv->lock`, so concurrent direct reads and buffered scans could interleave SPI commands if IIO direct/buffer exclusion is insufficient.
- Scan type declares unsigned 32-bit samples though the conversion helper returns a 24-bit value.

## Test/Build Signals
- Test both variants, reset GPIO and command reset paths, raw reads across all channels, triggered multi-channel scans, concurrent direct/buffer exclusion, and behavior on slow data-rate settings.
