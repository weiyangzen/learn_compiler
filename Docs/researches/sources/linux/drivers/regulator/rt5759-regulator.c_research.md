# Research: sources/linux/drivers/regulator/rt5759-regulator.c

## Purpose
This file implements an I2C buck regulator driver for Richtek RT5759 and RT5759A. It supports voltage selection, enable control, active discharge, ramp rate, operating mode, error flags, configurable over-current and thermal protection thresholds, and an RT5759A-only watchdog input.

## Important APIs/Data Structures
- `struct rt5759_priv` stores device, regmap, descriptor, and chip type from OF match data.
- `rt5759_regulator_ops` provides the regulator interface, including `set_over_current_protection` and `set_thermal_protection`.
- `rt5759_ramp_table[]` maps ramp delay selections.
- `rt5759_is_accessible_reg()` gates register access, allowing `RT5759A_REG_WDTEN` only for RT5759A.
- `rt5759_regulator_register()` fills the single buck descriptor dynamically.

## Control Flow
Probe allocates private data, stores chip type, initializes regmap, checks manufacturer ID, applies RT5759A watchdog property if supported, and registers the regulator. Descriptor setup uses a 10 mV step for RT5759 and a 12.5 mV step for RT5759A. OCP/OTP setters accept only protection severity and choose the nearest supported threshold.

## Dependencies
The driver depends on I2C, OF match data, regmap access callbacks, OF regulator init data, and the regulator core. It exposes compatibles `richtek,rt5759` and `richtek,rt5759a`.

## Integration Points
The I2C node itself carries regulator constraints and optional `richtek,watchdog-enable` for RT5759A. DT mode values map PSKIP to normal and FPWM to fast.

## Risks
`rt5759_set_mode()` writes the FPWM bit to `RT5759_REG_STATUS`, while `rt5759_get_mode()` reads `RT5759_REG_DCDCCTRL`; this asymmetry should be checked against hardware documentation. Protection setters silently ignore non-protection severity. Accessible-register filtering depends on `dev_get_drvdata()` being set before regmap access callbacks need chip type.

## Test/Build Signals
Build with I2C, regmap, OF, and regulator support. Runtime tests should validate manufacturer ID, both chip voltage step sizes, watchdog property on RT5759A only, mode set/get behavior, ramp selection, error flags from status bits, and protection threshold programming.
