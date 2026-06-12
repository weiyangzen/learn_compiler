# Research: sources/linux/drivers/thermal/st/st_thermal.h

## Purpose
Defines the shared interface between the STi thermal core and hardware frontends. It describes common regfield IDs, power states, frontend operation callbacks, compatible-data records, runtime sensor state, and exported core registration/PM symbols.

## Important APIs/data structures
- `enum st_thermal_regfield_ids` names common/frontend register fields such as `DCORRECT`, `OVERFLOW`, `DATA`, `INT_THRESH_HI`, `TEMP_PWR`, and `INT_ENABLE`.
- `enum st_thermal_power_state` defines `POWER_OFF` and `POWER_ON`.
- `struct st_thermal_sensor_ops` provides frontend callbacks for power control, regfield allocation, regmap initialization, IRQ registration/enabling.
- `struct st_thermal_compat_data` carries compatible-specific regfields, syscon compatible string, ops, default calibration, temperature adjustment, and critical temperature.
- `struct st_thermal_sensor` stores runtime device, zone, ops, compatible data, clock, regmap/regfields, IRQ, and MMIO base.
- Exports `st_thermal_register()`, `st_thermal_unregister()`, and `st_thermal_pm_ops`.

## Control flow
- Frontend drivers declare compatible-data tables using this header, then call `st_thermal_register()` from their probe path.
- The core stores frontend callback pointers in `struct st_thermal_sensor` and uses them during registration, PM, calibration, and unregister.
- Register-field IDs index arrays of `struct reg_field` supplied by the frontend.

## Dependencies
- Linux interrupt, platform-device, regmap, and thermal headers.
- Implemented by `st_thermal.c` and consumed by `st_thermal_memmap.c`.

## Integration points
- This header is the ABI for STi thermal frontend modules inside the kernel tree.
- `st_thermal_compat_data` allows multiple hardware access methods to share core thermal-zone registration and conversion logic.
- Shared PM ops let frontend platform drivers reuse core suspend/resume behavior.

## Risks
- `INT_THRESH_HI` and `TEMP_PWR` intentionally share enum value 0 because they are mutually exclusive; frontend regfield arrays must respect that convention.
- Bad `temp_adjust_val` or `calibration_val` in compatible data directly skews reported temperature.
- Missing frontend callbacks result in registration failure or incomplete hardware control.

## Test/build signals
- Compile validation comes from both core and frontend including this header.
- Runtime proof is successful frontend registration through `st_thermal_register()` and stable PM via exported `st_thermal_pm_ops`.
