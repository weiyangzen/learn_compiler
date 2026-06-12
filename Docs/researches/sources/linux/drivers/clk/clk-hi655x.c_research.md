# Research: sources/linux/drivers/clk/clk-hi655x.c

## Purpose
Registers the fixed 32.768 kHz clock output exported by Hi655x PMIC hardware and exposes prepare/unprepare control through the PMIC's regmap-backed clock register.

## Important APIs/data structures
- `struct hi655x_clk`: binds `struct hi655x_pmic *` to a `clk_hw`.
- `hi655x_clk_ops`: `.prepare`, `.unprepare`, `.is_prepared`, and `.recalc_rate`.
- PMIC register constants:
  `HI655X_CLK_BASE` and `HI655X_CLK_SET`.
- `hi655x_clk_driver`: platform driver instantiated by the PMIC MFD stack.

## Control flow
- `hi655x_clk_probe()` fetches the parent PMIC driver data, allocates `hi655x_clk`, optionally overrides the default clock name from `clock-output-names`, registers the clock, and adds an OF provider.
- `hi655x_clk_prepare()` / `hi655x_clk_unprepare()` delegate to `hi655x_clk_enable(hw, bool)` which updates the enable bit through `regmap_update_bits()`.
- `hi655x_clk_recalc_rate()` always returns `32768`, ignoring parent rate.
- `hi655x_clk_is_prepared()` reads the clock register and reports whether the clock-enable state bit is set.

## Dependencies
- Common clock framework.
- Hi655x PMIC MFD core and its regmap.
- Platform-driver and OF clock-provider helpers.

## Integration points
- Expects to be created as a child of the Hi655x PMIC device.
- Uses `devm_of_clk_add_hw_provider()` so DT consumers can reference the PMIC-provided low-frequency clock.

## Risks
- `hi655x_clk_is_prepared()` masks the read value with `HI655X_CLK_BASE` instead of `HI655X_CLK_SET`; the reported prepared state may be incorrect if that is not intentional.
- The clock is modeled as fixed-rate and single-output only; any PMIC variants with multiple outputs are out of scope here.
- No explicit validation exists for missing parent drvdata beyond a likely crash if the parent probe contract is broken.

## Test/build signals
- Small module-scoped platform driver with no custom tests.
- Build signal is mainly successful linkage against the Hi655x MFD/regmap APIs and OF clock-provider path.
