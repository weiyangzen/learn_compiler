# Research: sources/linux/drivers/clk/clk-cs2000-cp.c

## Purpose
Implements the Cirrus CS2000-CP fractional-N clock synthesizer as a single programmable output clock with dynamic or static ratio modes.

## Important APIs/data structures
- `struct cs2000_priv` owns the clk hardware, parent clocks, regmap, mode flags, and saved resume state.
- Ratio helpers `cs2000_rate_to_ratio()`, `cs2000_ratio_to_rate()`, `cs2000_ratio_set()`, and `cs2000_ratio_get()` translate between rates and the chip’s 32-bit ratio registers.
- `cs2000_select_ratio_mode()` chooses 12.20 versus 20.12 ratio format.
- `cs2000_ops` implements parent selection, rate calculation, prepare, and unprepare.

## Control flow
- `cs2000_probe()` allocates state, initializes regmap, fetches mandatory `clk_in` and `ref_clk` parents, registers the clock, and finally checks the chip revision.
- Registration reads DT booleans such as `cirrus,dynamic-mode` and `cirrus,clock-skip`, configures AUX output source, bounds the reference clock range, and seeds a 1:1 ratio in static mode.
- Rate changes freeze the device, select ratio mode, write four ratio bytes, select the active ratio channel, unfreeze, and cache the programmed rate for resume.
- Prepare enables device configuration and outputs, then polls `DEVICE_CTRL` for PLL lock.
- Resume reapplies the saved ratio because register contents are not assumed persistent across suspend.

## Dependencies
- I2C regmap access.
- Two parent clocks named `"clk_in"` and `"ref_clk"`.
- Device-tree properties for dynamic/static behavior and AUX output selection.
- PM late resume hook.

## Integration points
- Matches `compatible = "cirrus,cs2000-cp"` and I2C ID `"cs2000-cp"`.
- Publishes a single OF clock provider via `of_clk_add_hw_provider()`.
- Downstream consumers interact with it as a normal rate-programmable output clock.

## Risks
- The implementation only uses ratio channel 0 even though the silicon has multiple channels, so richer hardware features are intentionally left unused.
- Static mode ignores `clk_in` for parent selection, which matches hardware semantics but can confuse generic clock debugging if the board wiring suggests otherwise.
- PLL lock polling is bounded but coarse; persistent lock failures surface only at prepare time.

## Test/build signals
- No dedicated tests are present.
- Build/runtime signals include OF/I2C match tables, PM ops, revision logging, and successful provider registration.
