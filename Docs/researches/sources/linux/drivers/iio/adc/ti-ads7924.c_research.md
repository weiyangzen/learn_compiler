# Research: sources/linux/drivers/iio/adc/ti-ads7924.c

## Purpose

This I2C IIO driver supports the TI ADS7924 12-bit four-channel ADC. It configures the device for auto-scan conversion, exposes raw voltage and scale attributes, validates firmware channel children, manages reset, regulator power, acquisition timing, power-up timing, and returns the device to idle on teardown.

## Important APIs/Data Structures

- `struct ads7924_data` contains the device, regmap, VREF regulator, optional reset GPIO, ADC operation mutex, and `conv_invalid` stale-conversion flag.
- `ads7924_regmap_config` defines 8-bit registers and limits writable registers through `ads7924_is_writeable_reg()`.
- `ads7924_channels` defines four voltage channels whose addresses point at the upper result byte of each two-byte data register pair.
- `ads7924_get_adc_result()` reads a big-endian auto-incremented two-byte result and shifts out the lower padding bits.
- `ads7924_info` provides direct IIO `read_raw`.

## Control Flow

Probe allocates the IIO device, gets an optional reset GPIO, initializes the mutex and static channels, validates that at least one child node has a valid `reg`, initializes I2C regmap, enables the `vref` regulator, resets the device through GPIO or reset register, switches to auto-scan mode, registers an action to idle the ADC, programs minimum acquisition time and zero power-up time, marks the first conversion invalid, and registers the IIO device. A raw read locks the device, waits one conversion period if the mode was just entered, reads the channel result registers with auto-increment, and returns a 12-bit value. Scale reads the VREF regulator voltage and reports millivolts over `2^12`.

## Dependencies

The driver depends on I2C regmap, IIO direct mode, regulators, optional GPIO descriptors, firmware child nodes, and mutexes.

## Integration Points

It binds to OF compatible `ti,ads7924` and I2C ID `ads7924`. Firmware must provide valid channel child nodes and a `vref` supply. Userspace consumes raw and scale attributes through IIO.

## Risks

Child-node validation only checks that at least one valid child exists; the exported channel table remains all four channels. The first result after entering continuous conversion is treated as stale and delayed, so mode changes without updating `conv_invalid` could return old data. Reset GPIO timing is an educated guess because the source notes missing datasheet timing. Register writability is constrained by regmap, so adding features requires updating that table.

## Test/Build Signals

Build signals include I2C, regmap, GPIO, regulator, and IIO APIs. Runtime signals include probe failure without valid channel children or VREF, correct raw values after the initial stale-conversion delay, correct scale from regulator voltage, successful software or GPIO reset, and idle-mode action on driver cleanup.

