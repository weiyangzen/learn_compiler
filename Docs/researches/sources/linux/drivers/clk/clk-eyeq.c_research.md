# Research: sources/linux/drivers/clk/clk-eyeq.c

## Purpose
Implements Mobileye EyeQ5/EyeQ6 family clock exposure by reading PLL state from OLB registers and registering read-only fixed-factor, divider, and auxiliary-device-backed clocks. It supports both early boot provider creation and later platform-driver registration.

## Important APIs/data structures
- `struct eqc_pll`, `struct eqc_div`, and `struct eqc_fixed_factor` describe hardware clock nodes declaratively.
- `struct eqc_match_data` and `struct eqc_early_match_data` define SoC-specific topology and early/late split.
- `eqc_pll_parse_registers()` decodes PLL integer/fractional factors and spread-spectrum accuracy from register pairs.
- `eqc_probe_init_plls()`, `eqc_probe_init_divs()`, and `eqc_probe_init_fixed_factors()` translate descriptors into CCF clocks.

## Control flow
- Early init paths registered through `CLK_OF_DECLARE_DRIVER` allocate a onecell provider, prefill all slots with `-EPROBE_DEFER`, register only boot-critical PLLs/fixed-factors, and expose them before normal driver probe.
- Late `eqc_probe()` maps the OLB region, optionally creates auxiliary devices for reset/pinctrl/PHY blocks, allocates a larger provider that includes early and late clocks, marks early slots as errors, then registers remaining PLLs, dividers, and fixed factors.
- PLLs are exposed as fixed-factor clocks derived from the constant `"ref"` input after software decodes the hardware multipliers/dividers.
- Divider clocks use even-integer divider semantics and may reference early-provider parents by index when a direct `clk_hw *` is not yet available.

## Dependencies
- Platform driver plus early OF init hooks.
- MMIO access including 64-bit register reads.
- DT clock ID bindings for several EyeQ variants.
- Auxiliary bus for optional child devices.

## Integration points
- Matches multiple `mobileye,*-olb` compatibles and can create reset, pinctrl, and PHY auxiliary devices in addition to clocks.
- Publishes onecell OF clock providers both early and late so timer/UART users can boot before the platform driver probes.

## Risks
- The early/late dual-provider design is deliberate but complex; wrong slot counts or parent indexes would produce subtle `-EPROBE_DEFER` behavior instead of simple failures.
- PLL handling is read-only and assumes a stable reference clock named `"ref"`.
- Parsing spread-spectrum and downspread cases includes factor downshifting to fit 32-bit fixed-factor fields, so precision is very good but still intentionally approximate.

## Test/build signals
- No dedicated tests are present.
- Strong runtime signals are the `CLK_OF_DECLARE_DRIVER` hooks, builtin platform driver registration, and successful auxiliary-device creation for optional blocks.
