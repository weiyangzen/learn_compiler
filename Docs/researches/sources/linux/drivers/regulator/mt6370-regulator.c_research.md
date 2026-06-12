# Research: sources/linux/drivers/regulator/mt6370-regulator.c

## Purpose

This driver registers four MT6370 regulators: display bias boost, positive display bias, negative display bias, and vibrator LDO. It also exposes bypass, ramp, active-discharge, optional external GPIO control, and fault reporting where supported by the hardware.

## Important APIs and Data Structures

- `struct mt6370_priv` stores the parent regmap, device pointer, registered regulator devices, and whether external control is in use.
- `mt6370_regulator_descs[]` contains one descriptor for each rail with register fields, voltage ranges, ramp tables, bypass fields, and active-discharge fields.
- `mt6370_dbvboost_ops`, `mt6370_dbvout_ops`, and `mt6370_ldo_ops` provide rail-specific operation sets.
- `mt6370_get_error_flags()` maps hardware status bits to `REGULATOR_ERROR_OVER_CURRENT` and `REGULATOR_ERROR_UNDER_VOLTAGE`.
- `mt6370_of_parse_cb()` obtains an optional nonexclusive `enable` GPIO and configures external control.

## Control Flow

Probe allocates `mt6370_priv`, gets the parent regmap, registers all four regulators, stores their `rdev` pointers, and then registers six named threaded IRQs. Regulator operations are mostly standard regmap helpers. Display bias positive/negative regulators can be enabled either through registers or through optional enable GPIOs discovered during regulator OF parsing. Fault IRQ handlers call the regulator notifier chain for under-voltage or over-current events.

## Dependencies

The driver depends on a parent regmap provider, named platform IRQ resources, GPIO consumer APIs, OF regulator parsing, and the regulator core. It binds as the `mt6370-regulator` platform driver.

## Integration Points

The OF container is `regulators`, with child names matching `dsvbst`, `dsvpos`, `dsvneg`, and `vibldo`. Display bias positive/negative child nodes may provide an `enable-gpios` property consumed by the parse callback. Parent platform IRQ names must include `db_vpos_scp`, `db_vneg_scp`, `db_vbst_ocp`, `db_vpos_ocp`, `db_vneg_ocp`, and `ldo_oc`.

## Risks

`mt6370_regulator_irq_register()` does not explicitly check `platform_get_irq_byname()` before passing the result to `devm_request_threaded_irq()`, so negative IRQ lookup failures flow into request failure diagnostics. External control is global to display bias rails; the callback comments say all rails must use external control, but the first GPIO sets `use_external_ctrl` after attempting the register update only if it was already true, making mixed configurations worth testing on hardware. Fault flags rely on sticky/status semantics of `MT6370_REG_LDO_STAT` and `MT6370_REG_DB_STAT`; clearing behavior is not handled here.

## Test and Build Signals

Build should include GPIO, interrupt, regmap, and regulator support. Probe tests should confirm all four regulators register and all six IRQs can be requested. Runtime tests should cover bypass for the boost rail, voltage selection for all rails, ramp delay for positive/negative rails, active discharge, optional GPIO enable control, `get_error_flags()`, and notifier delivery for SCP/OCP interrupts.
