# Research: sources/linux/drivers/regulator/tps51632-regulator.c

## Purpose
This file implements an I2C regulator driver for the TI TPS51632 serial VID step-down controller. It exposes one DCDC regulator with selectable voltage, optional PWM DVFS configuration, VMAX programming, and slew-rate control.

## Important APIs and Data Structures
- `struct tps51632_chip` stores the device pointer, single regulator descriptor, registered `regulator_dev`, and regmap.
- `tps51632_dcdc_ops` uses regmap-backed voltage helpers plus `regulator_set_voltage_time_sel()` and custom `tps51632_dcdc_set_ramp_delay()`.
- `tps51632_regmap_config` defines 8-bit registers, Maple cache, readable/writeable callbacks, and volatile fault/monitor registers.
- `struct tps51632_regulator_platform_data` supplies init data and DVFS parameters from platform data or OF parsing.

## Control Flow
`tps51632_probe()` allocates chip state, fills the regulator descriptor with linear voltage metadata, obtains platform data or parses OF, validates DVFS voltage bounds, selects either the base-voltage register or normal voltage-select register as `vsel_reg`, initializes regmap, and calls `tps51632_init_dcdc()`.

`tps51632_init_dcdc()` optionally enables PWM DVFS, writes the base voltage selector, enables 20 mV DVFS steps when requested, and writes VMAX if it is configured and not already locked. It then writes the DVFS control register. Finally, probe registers the regulator with the framework.

Runtime voltage changes are delegated to `regulator_set_voltage_sel_regmap()`. Ramp-delay requests are translated into a bit position in the SLEW register, with `0` disabling the ramp setting.

## Dependencies
- I2C and regmap for device access.
- Regulator core and OF regulator parsing.
- Optional platform data or OF properties `ti,enable-pwm-dvfs` and `ti,dvfs-step-20mV`.
- `linux/regulator/tps51632-regulator.h` for platform data definitions.

## Integration Points
- I2C device ID and OF compatible are `tps51632` / `ti,tps51632`.
- Board constraints provide min and max voltages used as defaults for PWM DVFS base and max settings.
- The driver is registered at `subsys_initcall`, allowing early regulator availability.

## Risks
- The VMAX register locks after first write until power reset; incorrect initial programming cannot be corrected by a normal driver reload.
- `tps51632_dcdc_set_ramp_delay()` computes `BIT(bit)` from the requested delay; unusually large delays can select unsupported bits if constraints do not bound calls.
- PWM DVFS mode changes the `vsel_reg`, so platform data and regulator constraints must agree with the intended hardware control mode.

## Test and Build Signals
- Build with I2C, regmap, OF, and regulator support.
- Probe should fail cleanly on invalid DVFS base or max voltage.
- Runtime checks should read and set voltage selectors in both normal and PWM DVFS modes.
- Slew-rate testing should verify SLEW register writes for zero and nonzero ramp-delay requests.
