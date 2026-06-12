# Research: sources/linux/drivers/hwmon/gsc-hwmon.c

## Purpose

This driver exposes Gateworks System Controller hardware monitor channels through hwmon. It reads configured temperature, voltage, and fan channels from the GSC hwmon I2C interface and optionally exposes fan-control auto-point attributes.

## Important APIs/Data Structures

- `struct gsc_hwmon_data` owns the GSC parent pointer, platform data, regmap, per-type channel arrays, generated config arrays, channel-info structures, and chip-info object.
- `struct gsc_hwmon_platform_data` and `struct gsc_hwmon_channel` from platform data describe channel names, registers, modes, voltage dividers, and offsets.
- A custom `regmap_bus` routes regmap reads/writes to `gsc_read()` and `gsc_write()`.
- Extra PWM auto-point sysfs attributes read and write temperature thresholds from the fan base register region.

## Control Flow

- `gsc_hwmon_probe()` obtains platform data or builds it from firmware nodes, initializes regmap over the parent GSC device, partitions channels by mode, constructs hwmon config arrays, and registers with `devm_hwmon_device_register_with_info()`.
- `gsc_hwmon_get_devtree_pdata()` reads child nodes for label, register, mode, optional voltage offset, and optional voltage divider, and finds a sibling `gw,gsc-fan` base register.
- `gsc_hwmon_read()` reads two or three bytes depending on mode, reconstructs the little-endian value, then scales temperature, raw voltage, or fan readings.
- `gsc_hwmon_read_string()` returns channel labels from platform data.

## Dependencies

- Gateworks GSC MFD APIs and platform data definitions.
- regmap, firmware-node/OF parsing, hwmon generated channel support, and hwmon sysfs helper macros.
- The parent device must provide `gsc->i2c_hwmon` and `gsc_read()`/`gsc_write()` access.

## Integration Points

- Compatible string is `gw,gsc-adc`; platform driver name is `gsc-hwmon`.
- hwmon exposes labeled `temp`, `in`, and `fan` channels according to firmware or platform data.
- If `fan_base` is present, extra group `gsc_hwmon_groups` exposes `pwm1_auto_pointN_pwm` and `pwm1_auto_pointN_temp`.
- Voltage raw mode applies ADC reference, resolution, divider, and millivolt offset before reporting.

## Risks

- Channel arrays are capped at 16 per type; excess firmware channels fail probe.
- Temperature sign handling subtracts `0xffff` for values over `0x8000`; off-by-one behavior around negative values should be reviewed with hardware data.
- Auto-point PWM values are computed constants, while temperatures are writable hardware registers; userspace may assume both are writable.
- Firmware missing label, reg, or mode fails the whole driver.

## Test/Build Signals

- Build should resolve Gateworks MFD and platform-data headers.
- Firmware tests should include valid channel modes, invalid modes, missing required properties, and more than 16 channels.
- Runtime tests should validate scaling for `mode_temperature`, `mode_voltage_raw`, `mode_voltage_16bit`, `mode_voltage_24bit`, and `mode_fan`.
- Fan-base tests should verify auto-point temperature writes are clamped to 0-100000 millidegrees and round-trip through regmap.
