# Research: sources/linux/drivers/clk/versatile/clk-impd1.c

## Purpose
This file instantiates the two programmable IM-PD1 VCO clocks as platform-managed ICST clocks under an IM-PD1 syscon node.

## Important APIs/Data Structures
- `impd1_vco1_params` / `impd1_vco2_params` define the electrical bounds.
- `impd1_icst1_desc` / `impd1_icst2_desc` provide register offsets.
- `integrator_impd1_clk_spawn()` matches child compatibles, acquires the parent syscon regmap, and calls `icst_clk_setup()`.
- `integrator_impd1_clk_probe()` iterates all available child nodes.

## Control Flow
- Probe walks each available child node below `arm,im-pd1-syscon`.
- For each child, spawn selects VCO1 or VCO2 based on DT compatible, resolves the parent clock name, registers the ICST clock, and installs a simple clock provider on that child node.

## Dependencies
- Depends on syscon/regmap, DT child enumeration, and the generic ICST support from `clk-icst.c`.

## Integration Points
- Converts IM-PD1 child clock nodes into consumable DT clock providers.
- Uses `builtin_platform_driver()`, so it is expected to be present in built-in board-support configurations.

## Risks
- Any unexpected child compatible aborts that child with `-ENODEV`.
- Partial child registration is possible if one later child fails after earlier ones succeeded.

## Test/Build Signals
- Build success requires `CONFIG_INTEGRATOR_IMPD1` and the ICST support objects.
- Runtime signal is successful registration of each IM-PD1 child clock provider.
