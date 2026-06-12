# Research: sources/linux/drivers/clk/clk-max77686.c

## Purpose
Implements PMIC 32 kHz clock outputs for Maxim MAX77686, MAX77802, and MAX77620 devices. The driver exposes each PMIC-controlled low-frequency output as a prepared/unprepared fixed-rate CCF clock.

## Important APIs/data structures
- `struct max77686_hw_clk_info`: static per-output register metadata.
- `struct max77686_clk_init_data`: per-clock runtime object with regmap, `clk_hw`, and init data.
- `struct max77686_clk_driver_data`: driver-global state for one PMIC child device.
- Variant clock tables:
  `max77686_hw_clks_info[]`, `max77802_hw_clks_info[]`, `max77620_hw_clks_info[]`.
- `max77686_clk_ops`: `.prepare`, `.unprepare`, `.is_prepared`, `.recalc_rate`.

## Control flow
- `max77686_clk_probe()` allocates driver state, gets the parent PMIC regmap, selects the correct variant table from the platform-device ID, allocates per-clock objects, then registers each clock.
- Each clock's name comes from parent-node `clock-output-names` when available or falls back to the static table name.
- Prepare/unprepare update the corresponding PMIC register bit through `regmap_update_bits()`.
- `is_prepared` reads the register and tests the enable mask.
- All rates are modeled as fixed `32768`.
- For DT-backed parents, the probe publishes an indexed OF provider through `of_clk_max77686_get()`.
- MAX77802 additionally enables low-jitter mode by setting a dedicated register bit after clock registration.

## Dependencies
- Common clock framework.
- PMIC MFD headers and parent-provided regmap.
- Platform driver IDs plus optional DT provider support.
- `clkdev` registration for non-DT lookup paths.

## Integration points
- Runs as a child platform device under the PMIC MFD stack.
- Supports both clkdev lookup and OF phandle lookup.
- Variant selection is by platform-device ID rather than OF compatible.

## Risks
- `max77686_clk_unprepare()` passes `~mask` as the replacement value to `regmap_update_bits()`. The mask limits the effect, but this style is brittle and worth preserving carefully.
- `max77686_clk_is_prepared()` converts any regmap read error to `-EINVAL`, losing the original failure reason.
- The clock model is limited to simple enable bits and fixed 32 kHz rate; any PMIC-specific nuances beyond that are ignored.

## Test/build signals
- Module platform driver with three platform IDs and DT bindings referenced for consumer indices.
- No local tests; simplicity and reuse of regmap/CCF primitives are the main validation signals.
