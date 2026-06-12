# Research: sources/linux/drivers/regulator/bd71815-regulator.c

## Purpose
This file implements the ROHM BD71815 regulator driver. It exposes five buck converters, five LDOs, two fixed regulators, and a WLED current regulator through the regulator framework.

The driver also programs ROHM dynamic voltage scaling (DVS) levels from device tree, handles the special dual-register voltage scheme for buck1 and buck2, and supports an optional GPIO enable path for LDO4.

## Important APIs and Data Structures
- `struct bd71815_regulator` pairs a `regulator_desc` with an optional `struct rohm_dvs_config`.
- `bd71815_regulators[]` is the authoritative descriptor table for all BD71815 regulator IDs.
- `struct rohm_dvs_config` instances (`buck1_dvs`, `buck2_dvs`, `ldo*_dvs`, and others) describe run, SNVS, suspend, and LPSR state registers/masks.
- Macro builders (`BD71815_BUCK12_REG`, `BD71815_BUCK_REG`, `BD71815_LDO_REG`, `BD71815_FIXED_REG`, `BD71815_LED_REG`) keep descriptor fields consistent.
- Regulator ops groups separate LDOs, fixed rails, normal bucks, dual-DVS bucks, and the WLED current regulator.

## Control Flow
Generic OF parsing for DVS-capable rails goes through `set_hw_dvs_levels()`, which locates the enclosing `bd71815_regulator` and calls `rohm_regulator_set_dvs_levels()`.

Buck1 and buck2 use `buck12_set_hw_dvs_levels()`. If DT provides any DVS state voltage properties, the driver checks the current voltage register selection. If needed, it copies the inactive low-register value into the high-register path and switches selection before enabling hardware state-machine DVS. This avoids unexpected shutdown when suspend or LPSR state is configured disabled.

At runtime, `bd7181x_buck12_get_voltage_sel()` returns the selector from the active voltage register, or from the RUN register when hardware state-machine DVS is active. `bd7181x_buck12_set_voltage_sel()` writes the inactive register and flips `BD71815_BUCK_DVSSEL`, unless the state machine is controlling voltages, in which case it updates the RUN register only.

`bd7181x_led_set_current_limit()` wraps the generic current-limit setter and works around a hardware issue where changing LED current can spuriously alter enable state; it restores the previous state if a change is detected.

`bd7181x_probe()` obtains the parent regmap, optionally gets the `rohm,vsel` GPIO as LDO4 enable, disables `RESTARTEN` to allow ship mode, then registers every descriptor.

## Dependencies
- Parent regmap from the ROHM MFD device.
- ROHM common DVS helpers and register constants from `linux/mfd/rohm-generic.h` and `linux/mfd/rohm-bd71815.h`.
- Regulator core helpers for regmap-backed enable, voltage, current-limit, and ramp-delay operations.
- Device tree properties such as `rohm,dvs-run-voltage`, `rohm,dvs-suspend-voltage`, `rohm,dvs-lpsr-voltage`, `rohm,dvs-snvs-voltage`, and optional `rohm,vsel` GPIO.

## Integration Points
- Platform ID `bd71815-pmic` maps to `ROHM_CHIP_TYPE_BD71815`; driver name is `bd7181x-pmic`.
- Regulator child nodes are matched under the `regulators` node by names like `buck1`, `ldo1`, `ldodvref`, `ldolpsr`, and `wled`.
- Board constraints from DT drive initial DVS configuration through `of_parse_cb`.
- The WLED is modeled as `REGULATOR_CURRENT`, not a voltage regulator.

## Risks
- Buck1/buck2 voltage-register switching is subtle. Incorrect handling of `BD71815_BUCK_STBY_DVS` or `BD71815_BUCK_DVSSEL` can cause abrupt voltage changes or disabled state transitions.
- DVS parsing writes hardware state configuration during registration; bad DT values may alter suspend/LPSR behavior before consumers use the rails.
- The LED current-limit workaround assumes the generic setter may toggle hardware state and restores it after the fact; this path needs hardware regression testing.
- The probe disables `RESTARTEN`; that is a platform power-management behavior change, not just a regulator registration detail.

## Test and Build Signals
- Build with the ROHM BD71815 MFD headers and regulator framework enabled.
- Probe should succeed when a parent regmap exists and fail cleanly with `-ENODEV` when it does not.
- Device-tree tests should cover DVS voltage properties for buck1/buck2 and non-dual DVS rails.
- Runtime tests should verify buck1/buck2 voltage changes do not violate ramp expectations in software-selected mode, WLED current changes preserve enable state, and LDO4 works with and without the optional GPIO.
