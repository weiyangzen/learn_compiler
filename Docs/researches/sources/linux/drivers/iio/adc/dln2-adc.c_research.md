# Research: sources/linux/drivers/iio/adc/dln2-adc.c

## Purpose

This file implements the Diolan DLN-2 USB ADC adapter driver as an IIO device. It supports up to eight 10-bit voltage channels, direct reads through DLN2 command transfers, configurable sample frequency, and triggered buffered capture driven by DLN2 periodic events.

## Important APIs/Data Structures

`struct dln2_adc` stores the platform device, channel descriptors, DLN2 port number, current trigger channel, immutable IIO trigger, mutex, cached sample period, and a fixed demux table. `struct dln2_adc_demux_table` maps fixed eight-channel device data into the active IIO scan layout. `struct dln2_adc_get_all_vals` mirrors the device response for all channel values.

The IIO callbacks are `dln2_adc_read_raw`, `dln2_adc_write_raw`, and `dln2_update_scan_mode`. Buffered capture uses `dln2_adc_trigger_h`, `dln2_adc_triggered_buffer_postenable`, and `dln2_adc_triggered_buffer_predisable`. Device communication is via `dln2_transfer`, `dln2_transfer_tx`, and DLN2 command IDs.

## Control Flow

Probe allocates the IIO device, reads platform data for the DLN2 port, sets ADC resolution to 10 bits, queries channel count, clamps it to eight, creates channel descriptors plus a timestamp channel, allocates and registers an immutable IIO trigger, sets up triggered buffers, registers a DLN2 event callback for `DLN2_ADC_CONDITION_MET_EV`, and registers the IIO device.

Direct raw reads claim direct mode, lock the driver, enable the requested channel, enable the ADC port, read the value twice because the first value after enabling may be zero, disable the port and channel, unlock, and return the 10-bit value. Scale is fixed at 3.3 V / 1024. Sample frequency reads and writes convert between IIO frequency and the DLN2 millisecond event period, clamping the period to 65535 ms.

Scan-mode updates enable or disable all channels according to the active scan mask and rebuild the demux table. Buffer postenable enables the ADC port, chooses the first active channel as the periodic trigger source, and programs its event period. DLN2 event callbacks poll the IIO trigger; the trigger handler reads all channel values, demuxes active samples into the scan buffer, and pushes a timestamped buffer.

## Dependencies

The driver depends on the DLN2 MFD transport and event callback mechanism, platform data containing the DLN2 port, IIO core, IIO triggers, triggered buffers, and kfifo buffer support. It has no device-tree match table in this file; the MFD platform device supplies binding.

## Integration Points

It integrates with DLN2 USB command transport for ADC enable/disable, channel configuration, reads, and periodic event generation. The IIO trigger is immutable for this device, so buffered capture uses the device's own event source. Userspace controls sampling frequency through shared channel attributes.

## Risks

The first active scan channel becomes the shared periodic trigger source; if no real ADC channel is active, no trigger channel is set. Direct reads and buffered capture both enable/disable hardware state and are protected by the mutex plus direct-mode claim, so future paths must preserve those exclusions. The demux table assumes 16-bit values and a maximum of eight channels.

The driver relies on a documented quirk requiring two single-value reads after channel enable. Conflict masks from port enable are converted to `-EBUSY`, so pin sharing conflicts should be visible but depend on firmware response length.

## Test/Build Signals

Build coverage requires DLN2 MFD and IIO triggered buffers. Runtime tests should check channel count query and clamping, direct reads on each channel, scale and sample-frequency attributes, buffered capture with sparse and full scan masks, demux correctness, event callback polling, and cleanup unregistering the DLN2 event callback.
