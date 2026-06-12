# Research: sources/linux/drivers/thermal/st/st_thermal.c

## Purpose
Provides shared STi thermal sensor core routines used by hardware-specific frontends. It allocates common regmap fields, powers sensors on/off through frontend ops, applies default calibration, registers a thermal zone and hwmon sysfs, unregisters the device, and exports PM operations.

## Important APIs/data structures
- Uses `struct st_thermal_sensor`, `struct st_thermal_sensor_ops`, and `struct st_thermal_compat_data` from `st_thermal.h`.
- Core helpers: `st_thermal_alloc_regfields()`, `st_thermal_sensor_on()`, `st_thermal_sensor_off()`, and `st_thermal_calibration()`.
- Thermal op `st_thermal_get_temp()` reads overflow and data regfields, applies adjustment, and reports milli-Celsius.
- Exported APIs: `st_thermal_register()`, `st_thermal_unregister()`, and `st_thermal_pm_ops`.

## Control flow
- `st_thermal_register()` validates OF and match data, allocates sensor state, initializes the frontend regmap, allocates common and frontend-specific regfields, gets the `thermal` clock, optionally registers/enables IRQs, powers on the sensor, applies calibration, registers thermal zone ID 0, stores driver data, and adds hwmon sysfs.
- Temperature reads first check overflow, then read raw data, add the compatible-data adjustment, multiply by 1000, and return through the thermal framework.
- Calibration reads `DCORRECT`; when it is zero, it writes the compatible default calibration value.
- Unregister powers off hardware, removes hwmon, and unregisters the devm thermal zone.
- Suspend powers off the sensor. Resume powers on, reapplies calibration, and reenables IRQs through frontend ops if available.

## Dependencies
- `st_thermal.h` for core/front-end data contracts.
- Linux regmap/regmap-field, clocks, OF matching, platform devices, thermal OF registration, and hwmon thermal helper.
- Hardware frontend must provide regmap initialization, power control, and frontend regfield allocation ops.

## Integration points
- Exported symbols are consumed by `st_thermal_memmap.c`.
- Compatible-data tables provide register fields, default calibration, temperature adjustment, critical temperature, and frontend ops.
- Thermal framework integration is generic and frontend-independent.

## Risks
- Core assumes frontend ops are complete and correct; bad regfield descriptors or power control break all subsequent operations.
- Overflow returns `-EIO`, which can suppress thermal readings until hardware clears overflow.
- `devm_thermal_add_hwmon_sysfs()` return value is ignored, so hwmon creation failure is not fatal or visible here.
- Calibration writes defaults only when the field is zero, trusting bootloader-provided nonzero values.

## Test/build signals
- Build is controlled by `CONFIG_ST_THERMAL`.
- Linkage is validated by `st_thermal_memmap.o` using exported registration and PM symbols.
- Runtime validation includes successful core registration, calibrated temperature reads, hwmon sysfs, IRQ frontend operation, and suspend/resume recovery.
