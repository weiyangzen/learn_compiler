# Research: sources/linux/drivers/regulator/tps6287x-regulator.c

## Purpose
This file implements an I2C regulator driver for TI TPS62870/TPS62871/TPS62872/TPS62873 buck regulators. It supports pickable voltage ranges, ramp-rate programming, enable control, and forced-PWM mode.

## Important APIs and Data Structures
- `tps6287x_voltage_ranges` defines four 256-selector ranges with different minimums and steps.
- `tps6287x_reg_data` stores the preferred range selected from regulator constraints.
- `tps6287x_best_range()` chooses a fixed range when constraints apply a voltage that fits wholly inside one range.
- `tps6287x_map_voltage()` either confines mapping to the preselected range or falls back to generic pickable-range mapping.
- `tps6287x_reg` describes the single regulator, including VSET register, range register, ramp table, enable bit, and range selector bitfield.

## Control Flow
Probe allocates per-regulator range data, initializes I2C regmap, obtains OF regulator init data, computes the best voltage range from constraints, registers the descriptor, then stores the range data on `rdev->reg_data`.

Runtime operations use regulator helpers for enable, get/set pickable voltage selector, voltage listing, and ramp delay. The custom map callback ensures constraint-selected ranges stay stable when possible. Mode callbacks update the FPWM bit in `CTRL1`.

## Dependencies
- I2C, regmap, regulator core, OF regulator init data, linear range helpers, and bitfield definitions.
- Device-tree constraints are important because `apply_uV`, min, and max can lock mapping to one range.

## Integration Points
- OF compatibles and I2C IDs cover `tps62870` through `tps62873`.
- The driver exposes one regulator named `tps6287x`; it has no explicit `regulators_node` field in the descriptor.
- Regulator consumers can request ramp delay values from the table `{10000, 5000, 1250, 500}` uV/us.

## Risks
- `rdev->reg_data` is assigned after registration; callbacks invoked during registration would not see the range data.
- `tps6287x_get_mode()` returns `0` on regmap read error instead of propagating the error.
- Constraint-based range locking depends on `config.init_data`; absent init data leaves range unrestricted.
- Pickable selectors combine range prefix bits and raw selector bits, so range-prefix handling must stay aligned with regulator core expectations.

## Test and Build Signals
- Build with I2C, OF, regmap, regulator, and linear range support.
- Probe tests should cover constraints that fit one range and constraints spanning multiple ranges.
- Runtime tests should map voltages near range boundaries and verify range register programming.
- Ramp-delay and FPWM mode operations should be checked through regmap traces or hardware reads.
