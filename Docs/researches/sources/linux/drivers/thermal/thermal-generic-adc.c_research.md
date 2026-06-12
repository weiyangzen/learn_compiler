# Research: sources/linux/drivers/thermal/thermal-generic-adc.c

## Purpose
This file implements a generic devicetree ADC-backed thermal sensor driver. It reads an IIO channel, optionally maps ADC values through a temperature lookup table, registers a thermal zone, exposes hwmon, and re-exports the converted temperature as an IIO temperature channel.

## Important APIs and Data Structures
`struct gadc_thermal_info` stores the device, thermal-zone device, IIO channel, optional lookup table, and number of lookup entries. Thermal-zone ops use `gadc_thermal_get_temp()`. IIO callbacks use `gadc_thermal_read_raw()` and `gadc_thermal_iio_info`.

## Control Flow
Probe requires an OF node, obtains the `sensor-channel` IIO channel, parses `temperature-lookup-table` if present, registers thermal zone sensor 0 with `devm_thermal_of_zone_register()`, adds hwmon sysfs, and registers a new IIO device. Temperature reads call `iio_read_channel_processed()` and then either return the processed value directly or interpolate between table entries. The lookup table is interpreted as pairs of temperature and ADC reading.

## Dependencies
The driver depends on the IIO consumer API, IIO device registration, OF property parsing, thermal OF zone registration, and `thermal_hwmon` helpers. The OF compatible is `generic-adc-thermal`.

## Integration Points
The driver integrates ADC providers with the thermal core by consuming an IIO channel and registering a thermal-zone sensor. It also integrates with IIO clients by registering a processed `IIO_TEMP` channel whose value is the thermal-zone temperature.

## Risks
The interpolation assumes lookup-table ordering compatible with the `val >= adc` search; malformed or unsorted tables can produce incorrect interpolation. Without a lookup table, non-temperature IIO channels are only warned about, and their processed values are treated as millicelsius. Odd-length tables fail probe.

## Test and Build Signals
Build requires IIO and thermal support. Runtime signals include successful probe for `generic-adc-thermal`, valid `sensor-channel` acquisition, correct table parsing, thermal-zone temperature reads, hwmon attributes, and an IIO processed temperature channel matching the thermal-zone output.
