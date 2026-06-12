# Research: sources/linux/drivers/hwmon/ina2xx.c

## Purpose

`ina2xx.c` is the common I2C hwmon driver for INA219, INA226, INA234, INA260, and SY24655 power monitors. It exposes bus/shunt voltage, current, power, optional alerts/limits, optional update interval, optional average power, and a writable shunt-resistor calibration attribute for external-shunt devices.

## Important APIs and Data Structures

- `enum ina2xx_ids` identifies supported chips.
- `struct ina2xx_config` holds per-chip register defaults, alert support, internal-shunt status, average-power support, update interval support, calibration value, conversion shifts/divisors, bus LSB, power factor, and current shift.
- `struct ina2xx_data` stores selected config, chip id, shunt resistance, current/power LSBs, regmap, and I2C client.
- `ina2xx_get_value()` converts raw register values to hwmon units for shunt voltage, bus voltage, power, current, and calibration.
- `ina2xx_read_init()` detects reset/calibration loss and resynchronizes regmap before retrying reads.
- `ina226_alert_limit_read/write()` and `ina226_alert_read()` implement alert threshold and alarm semantics for alert-capable chips.
- `ina2xx_hwmon_ops` supplies modern hwmon visibility, read, and write callbacks.
- `shunt_resistor_show/store()` exposes software recalibration for external-shunt devices.

## Control Flow

Probe selects chip config from match data, initializes an I2C regmap, optionally enables a `vs` regulator, calls `ina2xx_init()`, and registers the hwmon device. External-shunt chips also receive the `shunt_resistor` attribute group; internal-shunt INA260 does not.

`ina2xx_init()` determines shunt resistance from the internal shunt, `shunt-resistor` property, or default value. It computes current and power LSBs with `ina2xx_set_shunt()`, writes the chip configuration default, configures alert latch/polarity for alert-capable devices, initializes SY24655 accumulation mode when needed, and writes calibration for external-shunt devices.

Read callbacks dispatch by hwmon type. Voltage and current reads use register conversion helpers. Current input is calculated from shunt voltage so it does not rely on current-register calibration. Power input uses `ina2xx_read_init()` so calibration loss after chip reset can be repaired. SY24655 average power reads a 48-bit EIN block and divides accumulator by sample count. Write callbacks program update interval averaging bits or alert thresholds.

## Dependencies

- I2C regmap with register cache, bypassed reads for alert/calibration checks, and SMBus block read for SY24655 EIN.
- Optional regulator named `vs`.
- hwmon chip-info registration and additional sysfs group support.
- Firmware properties: `shunt-resistor` and `ti,alert-polarity-active-high`.
- Match data from I2C IDs and OF compatibles.

## Integration Points

- Exposes `in0` shunt voltage, `in1` bus voltage, `curr1`, `power1`, optional critical/lcritical limits and alarms, optional `update_interval`, optional `power1_average`, and optional `shunt_resistor`.
- Alert-limit attributes share the single INA226 alert limit register, so setting one alert clears previous alert configuration before enabling the selected alert.
- Regmap cache synchronization doubles as chip-reset recovery when calibration is detected as zero.
- Compatible entries cover multiple vendor names for TI and Silergy/SY devices.

## Risks

- One physical alert-limit register means only one alert function is active at a time; writing a new limit disables previous alert masks.
- `ina2xx_read_init()` retries reset recovery but ultimately fails if calibration remains zero, which may happen with communication faults or unsupported hardware.
- Shunt resistor writes change software scaling but do not rewrite the fixed hardware calibration except through normal initialization design; users must understand this calibration model.
- Some conversion paths use integer arithmetic and clamping, so extreme thresholds can saturate silently.
- SY24655 average-power support depends on a 48-bit block read and accumulator-clear behavior configured at probe.

## Test and Build Signals

- Build requires I2C, regmap, optional regulator APIs, and hwmon.
- Probe should handle missing optional regulator as nonfatal `-ENODEV` and reject invalid shunt values.
- Functional tests should cover each chip's visibility matrix, regulator enable errors, reset recovery after calibration is zeroed, alert threshold exclusivity, update interval conversion, shunt resistor recalibration, and SY24655 average-power block reads.
