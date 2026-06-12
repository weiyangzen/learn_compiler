# Research: sources/linux/drivers/regulator/bd9576-regulator.c

## Purpose
This file implements regulator support for ROHM BD9576MUF and BD9573MUF PMICs. It registers six regulators, exposes voltage-listing/status behavior, and for BD9576 adds configurable over-voltage, under-voltage, over-current, and thermal notification support through the regulator IRQ helper framework.

BD9573 uses the same descriptor template but has reduced operations and no IRQ-backed protection configuration.

## Important APIs and Data Structures
- `struct bd957x_regulator_data` contains a `regulator_desc`, runtime `regulator_dev`, notification/error flags, protection limit registers and masks, voltage-protection ranges, and optional VOUTS1 external FET resistance.
- `struct bd957x_data` stores the six regulators, parent regmap, delayed-work placeholders, IRQ numbers, spinlock, and global error state.
- `bd957x_regulators` is the descriptor template and mutable runtime state for VD50, VD18, VDDDR, VD10, VOUTL1, and VOUTS1.
- Voltage tables and `linear_range` arrays model tuning and protection thresholds for fixed rails and VOUTS1 current limits.
- Ops arrays `bd9573_ops_arr` and `bd9576_ops_arr` select chip-specific operation sets per regulator ID.
- `devm_regulator_irq_helper()` descriptors map UVD, OVD, and thermal IRQs to regulator error notifications.

## Control Flow
Voltage listing uses custom helpers. `bd957x_list_voltage()` interprets a sign bit in the selector and indexes into fixed voltage tables. `bd957x_vout34_list_voltage()` calculates a plus/minus 10 mV tuning offset around the descriptor fixed voltage.

Protection configuration is handled through regulator callbacks. `bd9576_set_uvp()` and `bd9576_set_ovp()` reject unsupported protection semantics, track whether warning or error notifications are configured, and program the matching threshold register through `bd9576_set_limit()`. `bd9576_set_ocp()` supports VOUTS1 over-current limits and converts current to a FET voltage using either internal assumptions or `rohm,ocw-fet-ron-micro-ohms`. `bd9576_set_tw()` enables/disables thermal warning IRQ masking while respecting fixed protection limits.

IRQ handlers read PMIC status registers, build the affected regulator device mask, fill each `regulator_err_state` with the per-regulator notification/error flags, acknowledge status bits, and rely on `renable` callbacks to decide whether an IRQ can be unmasked again.

`bd957x_probe()` gets the parent regmap, handles optional GPIO-controlled VOUT1 mode, sets VDDDR fixed voltage according to `rohm,ddr-sel-low`, chooses BD9573 or BD9576 ops, registers all six regulators, and for BD9576 registers UVD, OVD, and thermal IRQ helpers if IRQs are available.

## Dependencies
- Parent MFD regmap and chip type from `linux/mfd/rohm-bd957x.h` and ROHM generic IDs.
- Regulator core APIs for protection callbacks, notification errors, IRQ helpers, and regmap enable/status helpers.
- GPIO consumer API for optional `rohm,vout1-en` control.
- Device properties `rohm,vout1-en-low`, `rohm,vout1-en`, `rohm,ddr-sel-low`, and VOUTS1 regulator property `rohm,ocw-fet-ron-micro-ohms`.
- Platform IRQ names `bd9576-uvd`, `bd9576-ovd`, and `bd9576-temp`.

## Integration Points
- Platform IDs are `bd9573-regulator` and `bd9576-regulator`; driver name and alias are `bd957x-pmic`.
- Regulator OF matches use names like `regulator-vd50`, `regulator-vdddr`, and `regulator-vouts1` under a `regulators` node.
- The regulator framework receives status-only ops for BD9573 and protection-capable ops for BD9576.
- IRQ helper registration connects hardware fault lines to regulator notifier events for consumers and system policy.

## Risks
- `bd957x_regulators` is a static mutable template. Probe mutates fixed voltage, ops, regmap, and notification state, so multiple PMIC instances would share state.
- Warning and error configurations for the same detection class are mutually constrained. The driver prioritizes error configuration over warning in some conflicts, which can surprise DT authors.
- VOUTS1 current-limit conversion depends on correct FET resistance. Bad `rohm,ocw-fet-ron-micro-ohms` values produce wrong protection thresholds.
- Optional IRQ registration failures other than probe deferral only warn and continue, leaving protection notification disabled.

## Test and Build Signals
- Build should include regulator IRQ helper support and BD957x MFD headers.
- Probe tests should cover BD9573 and BD9576 platform IDs, VDDDR voltage selection with and without `rohm,ddr-sel-low`, and VOUT1 GPIO-controlled mode.
- DT tests should cover protection limit configuration, VOUTS1 FET resistance parsing, and missing IRQ names.
- Runtime tests should inject or simulate UVD, OVD, thermal, and VOUTS1 OCW/OCP status bits and verify notifier/error mapping plus IRQ re-enable behavior.
