# Research: sources/linux/drivers/iio/adc/ti-ads131m02.c

## Purpose

This SPI IIO driver supports the ADS131M02/M03/M04/M06/M08 24-bit delta-sigma ADC family in direct-read mode. Its main role is to implement the device's fixed 24-bit SPI frame protocol, command acknowledgment, input CRC, output CRC, reset validation, reference selection, clock configuration, and per-variant channel layout.

## Important APIs/Data Structures

- `struct ads131m_configuration` describes each variant's channel table, name, reset acknowledgment, channel count, and support for external reference or crystal mode.
- `struct ads131m_priv` stores the IIO/SPI devices, selected configuration, scale values, reusable SPI transfer/message, mutex, and DMA-aligned frame buffers.
- `ADS131M_FRAME_BYTES()` and `ADS131M_CHANNEL_INDEX()` define the response/channel/CRC frame layout.
- `ads131m_write_reg_unlocked()` and `ads131m_read_reg_unlocked()` implement three-cycle WREG/RREG operations with ACK and CRC checks.
- `ads131m_info` exposes raw differential voltage reads and shared scale.

## Control Flow

Probe selects variant data, allocates the IIO device, obtains an optional reset controller, initializes the mutex and reusable full-duplex SPI message, enables `avdd`/`dvdd` and optional `refin`, enables the clock, parses `clock-names` to distinguish `xtal` from `clkin`, and initializes hardware. Reset is either a hardware reset pulse or a software RESET command whose ACK is checked against the compatible-specific value. Hardware initialization optionally programs the CLOCK register for external reference and crystal-disable bits, then enables input CRC in MODE while clearing reset and ANSI CRC bits. Raw reads send a NULL command with input CRC, inspect STATUS for prior input CRC errors, verify the output CRC over response plus channel words, and sign-extend the selected 24-bit channel.

## Dependencies

The driver depends on SPI, IIO direct mode, regulators, clocks, reset controls, mutexes, CRC-ITU-T, unaligned big-endian helpers, and firmware properties such as supplies, reset, clock names, and optional `refin`.

## Integration Points

It binds to OF/SPI IDs for `ti,ads131m02`, `ti,ads131m03`, `ti,ads131m04`, `ti,ads131m06`, and `ti,ads131m08`. Userspace sees differential voltage channels with raw and scale attributes. Board integration controls whether hardware reset, external reference, and crystal mode are used.

## Risks

All SPI operations share one frame-sized message and buffer, so the mutex is required for command atomicity. The command protocol is multi-cycle; skipping a NULL frame or CRC status check can desynchronize state. Hardware reset bypasses the software reset ACK check, reducing compatible-string validation. External reference scaling uses a 0.96 factor and only applies to variants that advertise external-reference support.

## Test/Build Signals

Build signals include SPI, CRC, regulator, reset, clock, and IIO API availability. Runtime validation should cover software reset ACK mismatch handling, raw reads with CRC verification, failures when clock setup is invalid, correct scale with internal and `refin` references, and successful probe across each channel-count variant.

