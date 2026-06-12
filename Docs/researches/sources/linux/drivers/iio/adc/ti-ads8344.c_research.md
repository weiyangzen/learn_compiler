# Research: sources/linux/drivers/iio/adc/ti-ads8344.c

## Purpose

This SPI IIO driver supports the TI ADS8344 16-bit eight-channel ADC. It exposes single-ended and differential voltage channels in direct mode, performs command/write plus delayed read conversions, and reports scale from a VREF regulator.

## Important APIs/Data Structures

- `struct ads8344` holds the SPI device, VREF regulator, mutex, one-byte command buffer, and three-byte response buffer.
- `ads8344_channels` defines eight single-ended channels plus eight differential pair directions.
- `ads8344_adc_conversion()` builds the command from start, single-ended/differential mode, channel address, and internal-clock power bits, then reads the 16-bit result.
- `ads8344_info` exposes the IIO `read_raw` callback.

## Control Flow

Probe allocates the IIO device, stores the SPI device, initializes the mutex, installs the static channel table, obtains and enables the `vref` regulator, registers a managed disable action, and registers the IIO device. A raw read locks the ADC state, calls `ads8344_adc_conversion()` with the channel address and differential flag, unlocks, and returns the converted value. A conversion writes one command byte, waits 9 microseconds, reads three response bytes, and reconstructs the 16-bit result from the bit-aligned byte stream. Scale reads the regulator voltage, converts to millivolts, and reports fractional-log2 with 16 bits.

## Dependencies

The driver depends on SPI, regulators, IIO direct mode, mutexes, delay helpers, and OF matching.

## Integration Points

It binds to OF compatible `ti,ads8344`. Userspace consumes raw and scale attributes for both single-ended and differential channel entries. Board integration must provide the `vref` regulator.

## Risks

The channel address order is not identical to the visible channel number, so changes to channel tables must preserve the ADS8344 mux encoding. The 9 microsecond conversion delay is fixed; reducing it risks reading before conversion completion. The command and RX buffers are shared among all reads and protected by a mutex. No triggered buffer is implemented, so high-rate acquisition would require new infrastructure.

## Test/Build Signals

Build signals include SPI, IIO, and regulator APIs. Runtime signals include probe failure without VREF, successful raw reads for single-ended and differential channels, scale matching regulator voltage, and stable results under concurrent sysfs reads due to mutex serialization.

