# Research: sources/linux/drivers/thermal/rockchip_thermal.c

## Purpose
Implements the Rockchip TSADC thermal driver across many Rockchip SoCs. It provides table-based raw-code/temperature conversion, SoC-specific TSADC initialization/control callbacks, thermal-zone registration for each channel, programmable high-temperature interrupts, hardware shutdown configuration, trim calibration support from nvmem, and suspend/resume reprogramming.

## Important APIs/data structures
- `struct chip_tsadc_table` describes a conversion table, data mask, and ascending/descending ADC order.
- `struct rockchip_tsadc_chip` is the per-SoC callback/config table, including channel count, trim slope, default TSHUT policy, GRF requirements, register-control methods, and conversion table.
- `struct rockchip_thermal_sensor` stores per-zone state, channel ID, OF child node, thermal zone, and trim offset.
- `struct rockchip_thermal_data` stores chip data, clocks, reset, GRF regmap, MMIO base, global trim data, TSHUT policy, and sensor array.
- Conversion helpers: `rk_tsadcv2_temp_to_code()` and `rk_tsadcv2_code_to_temp()`.
- Versioned hardware methods: `rk_tsadcv2/3/4/7/8_initialize()`, IRQ ack/control helpers, alarm/TSHUT programming helpers, and trim-code conversion.
- Driver entry points: `rockchip_thermal_probe()`, `rockchip_thermal_remove()`, suspend/resume callbacks, and thermal ops.

## Control flow
- Probe gets the IRQ, allocates private data and sensors, selects match data, maps TSADC MMIO, obtains reset and clocks, resets the controller, parses DT TSHUT/GRF/trim settings, initializes the SoC-specific TSADC block, maps child nodes by channel `reg`, registers each channel as a thermal zone, requests the threaded alarm IRQ, enables the controller, enables zones, and adds hwmon sysfs.
- Temperature reads call the chip's `get_temp` callback and subtract per-sensor trim temperature.
- `set_trips()` programs only the high alarm threshold using the SoC callback, adding back the sensor trim offset before conversion.
- Hardware shutdown setup is per sensor: choose GPIO or CRU path, set TSHUT mode, and program a trim-adjusted shutdown threshold capped by `RK_MAX_TEMP`.
- Alarm IRQ ack clears TSADC pending status and updates every registered sensor zone.
- Suspend disables thermal zones and TSADC control, disables clocks, and selects sleep pinctrl state. Resume enables clocks, resets/reinitializes TSADC, reprograms TSHUT for each sensor, enables control/zones, and restores default pinctrl state.

## Dependencies
- Linux thermal OF, hwmon helper, nvmem, clocks, reset framework, syscon/regmap, pinctrl PM, IRQ, MMIO, OF child nodes, and platform driver infrastructure.
- Device tree supplies SoC compatible, `rockchip,hw-tshut-*` properties, optional `rockchip,grf`, optional nvmem trim cells, and optional per-channel child trim cells.

## Integration points
- Matches many Rockchip compatibles from `px30` and `rv1108` through `rk3588`.
- Registers one thermal zone per TSADC channel and exposes hwmon sysfs.
- Uses GRF/syscon writes for analog power sequencing or routing on SoCs that need it.
- Hardware TSHUT integrates with either CRU reset or PMIC GPIO signaling, independent of Linux thermal policy.

## Risks
- Conversion accuracy depends on static piecewise-linear tables and correct ADC sort mode.
- DT defaults are accepted for missing TSHUT settings, but invalid polarity/mode fails probe.
- GRF is mandatory on some SoCs; missing phandle blocks probe.
- Trim handling has global and per-channel paths; incorrect nvmem values affect both reported temperature and TSHUT programming.
- Some callbacks and tables are heavily SoC-specific, so wrong match data can misprogram registers.

## Test/build signals
- Build is controlled by the top-level thermal Makefile/Kconfig entry for Rockchip thermal support.
- Probe errors identify missing IRQ, reset, clocks, GRF, DT parse failures, sensor registration failures, and IRQ request failures.
- Runtime validation includes per-zone temperature reads, high-trip alarm IRQs, hwmon entries, TSHUT programming, and suspend/resume with clocks and pinctrl restored.
