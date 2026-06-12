# Research: sources/linux/drivers/iio/adc/ti-ads131e08.c

## Purpose

This SPI IIO driver supports the TI ADS131E04, ADS131E06, and ADS131E08 simultaneous-sampling ADC family. It configures per-channel PGA gain and mux from child nodes, supports direct raw reads, sample-frequency control, internal or external reference voltage, an own-device IIO trigger, and triggered buffered acquisition from the DRDY interrupt.

## Important APIs/Data Structures

- `struct ads131e08_state` stores chip metadata, SPI device, trigger, ADC clock, optional VREF regulator, per-channel configuration, timing delays, readback length, completion, and transfer buffers.
- `ads131e08_info_tbl` identifies 4-, 6-, and 8-channel variants.
- `ads131e08_data_rate_tbl` and `ads131e08_pga_gain_tbl` translate user-visible rates/gains to register fields.
- `struct ads131e08_channel_config` records child-node `ti,gain` and `ti,mux` values.
- `ads131e08_iio_info` exposes raw, scale, sample frequency, available frequencies, and debugfs register access.

## Control Flow

Probe gets match data, allocates the IIO device, parses child channel nodes, requests the DRDY IRQ, creates and registers a trigger, sets up a triggered buffer, enables optional external VREF, enables `adc-clk`, computes command decode/reset delays, and runs initial configuration. Initial configuration resets the device, disables continuous read mode, sets the default 1 kSPS data rate, configures reference voltage, applies per-channel gain/mux settings, powers down unused hardware channels, and performs offset calibration. Direct reads issue `START`, wait for DRDY completion, read an RDATA frame, and stop conversion. Buffered reads either use the own trigger to read data after DRDY or run a start/wait/read/stop cycle for external triggers, then pack 16- or 24-bit channel data into 32-bit scan storage.

## Dependencies

The driver depends on SPI, IIO trigger and triggered-buffer helpers, IIO sysfs attributes, clocks, regulators, firmware child nodes, completions, and unaligned big-endian access.

## Integration Points

It binds to `ti,ads131e04`, `ti,ads131e06`, and `ti,ads131e08` via OF or SPI IDs. Device tree child nodes define enabled channels and optional `ti,gain`/`ti,mux`; absent child nodes fail probe. The SPI IRQ is mandatory and acts as DRDY.

## Risks

The code assumes child channel indices are valid and uses hardware channel numbers as scan indices, so malformed firmware can disturb scan layout. Data width changes at 32/64 kSPS require special packing; regressions there can corrupt buffered samples. Offset calibration is explicitly pre-triggered to avoid later timeout, so removing that sequence would affect first reads. Debugfs read returns a negative value both as data assignment and error, which requires careful caller interpretation.

## Test/Build Signals

Build signals include successful compilation with SPI, IIO trigger, regulator, and clock APIs. Runtime signals include probe rejection without DRDY or child channels, valid `sampling_frequency_available`, successful raw reads at all advertised rates, buffer captures from the own trigger, and scale reflecting external VREF or selected internal 2.4/4.0 V reference divided by channel gain.

