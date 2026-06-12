# Research: sources/linux/drivers/iio/adc/ti-ads7138.c

## Purpose

This I2C IIO driver supports TI ADS7128/ADS7138 eight-channel ADCs. It exposes recent, peak, trough, scale, sampling-frequency, oversampling, and threshold event controls while configuring the device for automatic sequencing, statistics, digital window comparison, and runtime conversion-mode changes.

## Important APIs/Data Structures

- `struct ads7138_data` holds the I2C client, AVDD/VREF regulator, chip metadata, and a mutex for read-modify-write I2C access.
- `struct ads7138_chip_data` identifies variant name and channel count.
- `ads7138_samp_freqs_bits` and `ads7138_oversampling_ratios` map IIO values to register encodings.
- `ads7138_i2c_*()` helpers implement the device-specific opcode protocol for single writes, bit set/clear, block writes, and block reads.
- `ti_ads7138_info` connects raw, available, write, and event IIO callbacks.

## Control Flow

Probe allocates the IIO device, stores match data, initializes the mutex, declares all voltage channels, optionally requests a threaded low-level shared IRQ for events, and calls `ads7138_init_hw()`. Hardware initialization obtains AVDD, validates its voltage, resets the chip, enables auto conversion mode, enables statistics and digital window comparator, selects all channels for auto sequencing, and starts automatic sequence mode. Raw reads fetch per-channel recent/max/min registers. Sampling frequency and oversampling writes translate requested values to bit fields and update the relevant registers. Event callbacks read/write high and low thresholds, hysteresis, and per-channel alert enable bits. The IRQ handler verifies the event flag, reads high/low event flag registers, pushes IIO threshold events, and clears flags by writing `0xff`.

## Dependencies

The driver depends on I2C master transfers, IIO events, runtime PM, regulators, firmware match data, mutexes, and little-endian unaligned helpers.

## Integration Points

It binds to `ti,ads7128` and `ti,ads7138` via OF or I2C IDs. Userspace integrates through IIO channel attributes and event interfaces. An optional IRQ line enables threshold event delivery; without it, threshold configuration still exists but no event push path runs.

## Risks

Several register updates are read-modify-write sequences over I2C, so missing the mutex would race concurrent sysfs accesses. Threshold packing uses 12-bit values split across two registers with hysteresis occupying low bits, making off-by-nibble errors likely. Runtime suspend/resume only toggles conversion mode and assumes other configuration persists. The IIO device advertises the full static channel table even though chip data also stores channel count.

## Test/Build Signals

Build coverage requires I2C, IIO event, regulator, and PM APIs. Runtime signals include successful auto-sequence startup, readable recent/peak/trough values, available lists for sample frequency and oversampling, rejected invalid frequency/OSR/threshold values, event delivery on rising/falling thresholds, and conversion mode changes on runtime suspend/resume.

