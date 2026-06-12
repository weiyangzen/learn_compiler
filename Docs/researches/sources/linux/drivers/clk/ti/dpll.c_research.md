# Research: sources/linux/drivers/clk/ti/dpll.c

## Purpose
This file is the DPLL object-construction layer for TI clocks. It maps DT-compatible strings to `struct dpll_data` templates and `clk_ops`, resolves control/idlest/mult-div/SSC registers from DT, handles deferred parent resolution, and registers DPLL and DPLL-x2 clocks with the common clock framework.

## Important APIs/data structures
- Multiple `clk_ops` tables such as `dpll_ck_ops`, `dpll_core_ck_ops`, `dpll_no_gate_ck_ops`, `dpll_m4xen_ck_ops`, and `dpll_x2_ck_ops`.
- `_register_dpll()`: final registration step after reference and bypass parents are resolved.
- `_register_dpll_x2()`: registration path for virtual x2 outputs.
- `of_ti_dpll_setup()`: common constructor that clones a `dpll_data` template, reads DT properties, resolves registers, and sets DPLL modes/features.
- Many `CLK_OF_DECLARE` entry points keyed by SoC and DPLL flavor.

## Control flow
Each compatible-specific setup function builds a stack `dpll_data` template and passes it into `of_ti_dpll_setup()`. That function allocates the runtime `clk_hw_omap`, clones the template, fills parent names, translates DT register entries, applies properties such as `ti,low-power-stop`, `ti,low-power-bypass`, `ti,lock`, `ti,min-div`, and optional SSC parameters, then calls `_register_dpll()`.

`_register_dpll()` is intentionally deferred-parent-aware. It fetches the reference and bypass clocks via `of_clk_get()`. If either is not ready, it schedules itself through `ti_clk_retry_init()` instead of failing permanently. Once both are present, it registers the DPLL and publishes the provider.

The x2 path is simpler: `_register_dpll_x2()` builds a `clk_hw_omap` with one parent and optional `clksel_reg` for OMAP4 gate-control semantics, then registers it immediately.

## Dependencies
- Generic DPLL math from `clkt_dpll.c`.
- OMAP3/4 runtime DPLL control from `dpll3xxx.c` and `dpll44xx.c`.
- Core TI registration/retry helpers from `clk.c`.
- Public DPLL type definitions and enums from TI clock headers.

## Integration points
- DT nodes with compatible strings like `"ti,omap4-dpll-clock"` and `"ti,am3-dpll-no-gate-clock"` are constructed here.
- Later runtime rate changes use the `clk_ops` tables wired up in this file.
- SoC boot code such as `clk-7xx.c` depends on names registered by this file for `clk_set_rate()`.

## Risks
- DT register ordering is overloaded and variant-specific; mismatched `reg` layouts break setup without much structural validation.
- Deferred parent resolution relies on retry passes rather than real dependency tracking.
- The setup function mixes many SoC-specific features into one path, which raises the chance of template/property mismatches.

## Test/build signals
- Build signal: large set of `CLK_OF_DECLARE` entries proves this is the central DPLL constructor.
- Runtime signal: missing parent clocks generate `retry later` debug messages rather than hard failures.
- Runtime signal: SSC-related properties are only effective for templates with SSC masks populated.
