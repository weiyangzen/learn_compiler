# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-mux.c

## Purpose
This file implements UniPhier mux clocks using arbitrary per-parent mask/value pairs instead of a simple contiguous selector field.

## Important APIs/data structures
- `struct uniphier_clk_mux`: runtime object storing regmap, target register, and parallel `masks[]` / `vals[]` arrays.
- `uniphier_clk_mux_set_parent()`: writes the selected mask/value pair.
- `uniphier_clk_mux_get_parent()`: reads the register and finds the first parent whose masked value matches.
- `uniphier_clk_mux_ops`: mux-style determine-rate plus custom get/set-parent.
- `uniphier_clk_register_mux()`: allocator/registrar.

## Control flow
Registration stores the arrays provided by the descriptor and registers the clock as `CLK_SET_RATE_PARENT`.

At runtime, `set_parent()` writes only the bits relevant to the chosen parent using `regmap_write_bits()`. `get_parent()` scans all parent definitions until it finds a matching `(mask, value)` pair.

## Dependencies
- Regmap.
- Common clock framework mux determine-rate helper.
- `clk-uniphier.h` descriptor definitions.

## Integration points
- SD and SoC-glue clocks in `clk-uniphier-mio.c` and `clk-uniphier-sys.c` use this primitive.
- `clk-uniphier-core.c` dispatches mux descriptors here.

## Risks
- Parent selection correctness depends on mask/value pairs being mutually distinguishable.
- `get_parent()` returns `-EINVAL` through a `u8` result type on mismatch, similar to the CPU gear path.

## Test/build signals
- Build signal: primitive mux registration helper used by the UniPhier core.
- Runtime signal: reading back a parent immediately after setting it should resolve to the same descriptor index.
