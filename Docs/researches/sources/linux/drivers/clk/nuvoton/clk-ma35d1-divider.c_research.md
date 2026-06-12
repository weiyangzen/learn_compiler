# Research: sources/linux/drivers/clk/nuvoton/clk-ma35d1-divider.c

## Purpose
Implements the MA35D1 ADC clock divider, a custom divider whose encoded values represent even divisors and optionally set a mask bit when the divider is updated.

## Important APIs/Data Structures
- `struct ma35d1_adc_clk_div` stores the register location, field geometry, update mask, generated divider table, and synchronization lock.
- `ma35d1_clkdiv_recalc_rate()` reads the raw field, converts it to an effective divisor, and delegates to `divider_recalc_rate()`.
- `ma35d1_clkdiv_determine_rate()` relies on `divider_determine_rate()` with `CLK_DIVIDER_ROUND_CLOSEST`.
- `ma35d1_clkdiv_set_rate()` computes the encoded field via `divider_get_val()`, writes `(value - 1)`, and optionally sets `mask_bit`.
- `ma35d1_reg_adc_clkdiv()` allocates the object and synthesizes a `clk_div_table` where the hardware value maps to divisors `2, 4, 6, ...`.

## Control Flow
Callers only see the exported registration helper. During registration it builds a device-managed divider table based on field width, attaches the parent with `clk_parent_data`, and registers the new `clk_hw`. Subsequent rate operations use the generated table to translate between clock rates and the unusual even-divisor hardware encoding.

## Dependencies
Depends on the generic divider helpers in CCF, direct MMIO access, `spin_lock_irqsave()` around the shared register, and declarations from `clk-ma35d1.h`.

## Integration Points
`clk-ma35d1.c` uses this helper for the ADC divider node inside the full MA35D1 clock tree, rather than using the generic `devm_clk_hw_register_divider()` path.

## Risks
The helper manufactures its divider table from the field width, so any mismatch with the real hardware encoding affects every representable rate. The `(value - 1)` write convention is easy to break if callers ever try to reuse the helper for a non-ADC field.

## Test/Build Signals
Compile coverage comes from `CONFIG_CLK_MA35D1`. Runtime checks should verify ADC-related clocks round to the expected even divisors and that the optional mask bit update does not disturb adjacent register fields.
