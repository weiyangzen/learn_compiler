# Research: sources/linux/drivers/clk/versatile/clk-icst.c

## Purpose
This file adapts ARM ICST307/ICST525-style programmable oscillators to the common clock framework, including several board-specific control register encodings used across Integrator and Versatile platforms.

## Important APIs/Data Structures
- `struct clk_icst` stores regmap access, control register offsets, cloned ICST parameters, cached rate, and an `enum icst_control_type`.
- `vco_get()` decodes hardware register fields into `struct icst_vco` for multiple hardware layouts.
- `vco_set()` writes the correct bit pattern after unlocking the controller with `VERSATILE_LOCK_VAL`.
- `icst_recalc_rate()`, `icst_determine_rate()`, and `icst_set_rate()` bridge the ICST math helpers to common clock framework ops.
- `icst_clk_setup()` and `icst_clk_register()` are exported constructors used by other drivers.
- `of_syscon_icst_setup()` is the DT init hook for syscon-child ICST clocks.

## Control Flow
- Registration clones the parameter table, binds regmap access and control type, and registers a `clk`.
- Rate reads call `vco_get()`, then `icst_hz()` from `icst.c`.
- Rate changes either map directly to primitive board-specific encodings or convert the requested rate to a `struct icst_vco` using `icst_hz_to_vco()` and then push it with `vco_set()`.
- DT setup reads offsets and compatibility strings from child nodes under a syscon, selects the right parameter/control-type pairing, creates a clock, and adds a simple provider.

## Dependencies
- Depends on common clock framework, regmap, syscon, local `icst.h` math helpers, and `clk-icst.h` descriptors.

## Integration Points
- Used by `clk-versatile.c` and `clk-impd1.c` through exported setup/register helpers.
- Handles a wide set of DT compatibles via `CLK_OF_DECLARE`, so early boot clock availability depends on this file.

## Risks
- Several board-specific paths hard-code frequency bounds or quantization behavior based on documentation, so undocumented variants may not fit.
- `of_syscon_icst_setup()` intentionally leaks the parent node reference because the mapping is used permanently; that is acceptable in early init but unconventional.
- Some requested rates are coerced to coarse steps, especially on Integrator/AP and PCI variants.

## Test/Build Signals
- Build success requires `REGMAP_MMIO`, OF support, and the ICST math helper object.
- Runtime signals are successful early DT registration and stable rate switching on reference boards.
