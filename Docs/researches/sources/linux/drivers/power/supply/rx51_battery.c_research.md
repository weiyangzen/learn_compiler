# Research: sources/linux/drivers/power/supply/rx51_battery.c

## Purpose
`rx51_battery.c` is a platform power-supply driver for the Nokia RX-51/N900 battery. It reads IIO ADC channels for battery voltage, temperature, and BSI resistance-derived full-charge design capacity, then exposes those readings as a simple battery power supply.

## Important APIs and Data Structures
- `struct rx51_device_info` stores the device, registered battery supply, descriptor, and three IIO channels: `temp`, `bsi`, and `vbat`.
- `rx51_battery_read_adc()` wraps `iio_read_channel_average_raw()`.
- `rx51_battery_read_voltage()`, `rx51_battery_read_temperature()`, and `rx51_battery_read_capacity()` convert raw ADC samples into power-supply units.
- Two temperature tables implement direct and binary-search conversion from raw thermistor ADC values to tenths of Celsius.
- `rx51_battery_get_property()` exposes technology, max design voltage, present, voltage now, temperature, and full design charge.

## Control Flow
- `rx51_battery_probe()` allocates driver state, fills a `power_supply_desc`, obtains the three named IIO channels, and registers `rx51-battery`.
- Property reads synchronously sample the relevant IIO channel and convert the value.
- Temperature conversion rejects raw values outside the 10-bit ADC range and returns `-EINVAL` via sentinel checks.

## Dependencies
- Linux platform driver, power_supply framework, IIO consumer API, device-managed allocation, and optional OF matching.
- The device tree compatible is `nokia,n900-battery`; channel names must be `temp`, `bsi`, and `vbat`.

## Integration Points
- User space sees a single `POWER_SUPPLY_TYPE_BATTERY` named `rx51-battery`.
- The driver relies on another ADC/IIO provider for the physical readings; it does not manage charger state.

## Risks
- `POWER_SUPPLY_PROP_PRESENT` treats any nonzero return from `rx51_battery_read_voltage()` as present, so negative ADC errors can be reported as present before the final sentinel check.
- Capacity conversion divides by `1024 - capacity`; a raw BSI value of 1024 would divide by zero if ever returned.
- Temperature lookup is table-based and hardware-specific; invalid calibration or alternate batteries can produce misleading readings.

## Test/Build Signals
- Build signal is `module_platform_driver(rx51_battery_driver)` with OF and platform aliases.
- Runtime validation should confirm all three IIO channels bind, voltage conversion is sane, boundary raw temperature values return errors, and power_supply properties use expected units.
