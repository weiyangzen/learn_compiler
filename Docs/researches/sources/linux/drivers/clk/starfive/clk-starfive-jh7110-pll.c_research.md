# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-pll.c

## Purpose
This file is the dedicated PLL driver for the three JH7110 PLL outputs. It models their register layout, exposes rate calculation and preset-based rate selection, and publishes the PLL clocks as a standalone provider.

## Important APIs/Data Structures
`struct jh7110_pll_preset` encodes the allowed frequencies and register settings. `struct jh7110_pll_info` describes per-PLL register offsets, masks, and shifts. Runtime state uses `struct jh7110_pll_priv` plus one `struct jh7110_pll_data` per output. Core helpers are `jh7110_pll_regvals_get()`, `jh7110_pll_recalc_rate()`, `jh7110_pll_determine_rate()`, and `jh7110_pll_set_rate()`.

## Control Flow
The built-in probe resolves the parent syscon regmap from the parent DT node, registers three clock hardware instances, and publishes them through `jh7110_pll_get()`. At runtime, rate determination picks the highest preset not exceeding the request when the parent is the expected 24 MHz oscillator; otherwise it falls back to recalc from hardware state.

## Dependencies
It depends on `regmap`, `syscon_node_to_regmap()`, the JH7110 binding header, and generic clock-provider infrastructure. Debugfs support is optional and local to this file.

## Integration Points
It binds to `starfive,jh7110-pll` and exports clocks by index through `devm_of_clk_add_hw_provider()`. The JH7110 system clock driver can consume these outputs by firmware clock names when present.

## Risks
Only preset frequencies are supported, so callers that assume arbitrary rates will get `-EINVAL` on set-rate. The recalc path also contains explicit mode interpretation using `dacpd` and `dsmpd`; wrong mode semantics or unexpected parent rate breaks reported frequencies.

## Test/Build Signals
Key signals are successful built-in provider registration, correct preset selection for the 24 MHz parent case, sane debugfs register dumps, and successful integration with the JH7110 system clock driver when PLL clocks are provided by DT instead of fallback fixed factors.
