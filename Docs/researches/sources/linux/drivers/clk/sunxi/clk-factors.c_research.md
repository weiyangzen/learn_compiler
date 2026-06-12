# Research: sources/linux/drivers/clk/sunxi/clk-factors.c

## Purpose
This file provides the reusable legacy SUNXI “factor clock” implementation, supporting clocks whose rates are expressed through N/K/M/P-style register fields and optional mux/gate stages.

## Important APIs/Data Structures
- `clk_factors_recalc_rate()`, `determine_rate()`, and `set_rate()` implement the core `clk_ops`.
- `struct factors_request` is the exchange format between the generic helper and SoC-specific factor calculators.
- `__sunxi_factors_register()` allocates `struct clk_factors`, optional gate/mux stages, registers a composite clock, and installs the OF provider.
- Public wrappers are `sunxi_factors_register()`, `sunxi_factors_register_critical()`, and `sunxi_factors_unregister()`.

## Control Flow
- Recalc reads the raw factor fields and either calls a custom `recalc` callback or applies the generic `(parent * N * (K + 1) >> P) / (M + 1)` formula.
- Determine-rate iterates parents, asks the SoC-specific `getter` callback for factor choices, and picks the best child rate not exceeding the request.
- Set-rate calls the same `getter`, writes the factor fields, and delays roughly `500us` scaled by rate to let PLLs settle.
- Registration builds a composite clock with optional mux and gate subcomponents and publishes it as an OF provider.

## Dependencies
- Linux clock-provider, delay, MMIO, OF-address, slab, and string helpers.
- Local `clk-factors.h`.

## Integration Points
- This helper underpins `clk-mod0.c` and any other legacy factor-based drivers in this directory.
- Parent muxing and gating are optional and driven by `struct factors_data`.

## Risks
- The register-write settle delay is heuristic.
- Cleanup comments note that the composite clock path leaks “a bit” on some failure/unregister paths, which is acceptable for legacy usage but worth remembering.
- Rate selection policy is floor-style and callback-driven, so correctness depends heavily on per-clock `getter` implementations.

## Test/Build Signals
- Build signal is compilation whenever `CONFIG_CLK_SUNXI` is enabled.
- Runtime signals are successful registration of factor-based providers and correct SoC-specific rate behavior through their `getter` callbacks.
