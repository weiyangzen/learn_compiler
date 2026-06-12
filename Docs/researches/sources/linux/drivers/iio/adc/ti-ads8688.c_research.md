# Research: sources/linux/drivers/iio/adc/ti-ads8688.c

## Purpose

This SPI IIO driver supports TI ADS8684 and ADS8688 ADCs. It exposes direct and triggered-buffer voltage sampling plus per-channel input range control through scale and offset attributes.

## Important APIs/Data Structures

- `struct ads8688_state` stores the mutex, chip info, SPI device, reference voltage, per-channel range state, and aligned command/data buffers.
- `ads8688_range_def` maps range enum values to scale multipliers, offsets, and programmable register values.
- `ads8688_chip_info_tbl` selects four- or eight-channel static IIO tables.
- `ads8688_info` provides raw, scale, offset, write, write-format, and available attribute callbacks.
- `ads8688_trigger_handler()` scans active channels and pushes timestamped samples.

## Control Flow

Probe reads an optional `vref` regulator voltage or falls back to the internal 4096 mV default, selects chip info from the SPI ID, forces SPI mode 1, initializes the IIO device, resets the ADC, initializes the mutex, sets up a triggered buffer, and registers the device. Raw reads lock the state and call `ads8688_read()`, which sends a manual channel command followed by a NOOP frame to receive the result. Scale and offset reads report values from the current channel range. Writes to scale or offset validate that the requested combination is one of the legal range table entries, program the channel range register, and update cached channel state.

## Dependencies

The driver depends on SPI, IIO triggered-buffer helpers, optional regulator voltage reading, mutexes, sysfs/IIO attributes, and big-endian transfer helpers.

## Integration Points

It binds to `ti,ads8684` and `ti,ads8688` through OF or SPI IDs. Userspace can read raw samples, select input ranges via scale/offset, inspect available scale/offset lists, and enable triggered buffered capture.

## Risks

The source selects chip info through `spi_get_device_id()`, so OF-only matching still depends on a corresponding SPI device ID name. Range writes must preserve valid scale/offset combinations; the code rejects switching to offset zero from the widest bipolar range. The trigger handler calls `ads8688_read()` without taking `st->lock`, so concurrent range programming and buffered reads can share SPI data buffers unless upper IIO serialization prevents it.

## Test/Build Signals

Build signals include SPI, IIO triggered buffer, sysfs, and regulator APIs. Runtime signals include successful reset, valid raw reads for all channels, range register updates reflected in scale/offset reads, rejection of illegal scale/offset combinations, and buffered captures matching active scan masks.

