# Research: sources/linux/drivers/clk/imx/clk-composite-7ulp.c

## Purpose
Builds composite PCC clocks for i.MX7ULP/i.MX8ULP by combining optional mux, fractional divider, and gate pieces around the PCC register layout, with optional software-reset handling on enable.

## Important APIs/Data Structures
Key helper is `imx_ulp_clk_hw_composite()`, wrapped by `imx7ulp_clk_hw_composite()` and `imx8ulp_clk_hw_composite()`. It allocates generic `clk_mux`, `clk_fractional_divider`, and `clk_gate` pieces based on flags like `mux_present`, `rate_present`, `gate_present`, and `has_swrst`.

## Control Flow
The helper first checks the PCC present bit (`PCG_PR_MASK`) and bails out with `NULL` if the slice is absent. It allocates requested subclocks, optionally forces the gate off during initialization so later parent/rate changes are legal, then registers a composite clock with gate-parent-rate gating flags; `pcc_gate_enable()` also deasserts software reset after enabling and uses short delays/readbacks to flush writes.

## Dependencies
Depends on the generic fractional divider helper in `../clk-fractional-divider.h`, common clock mux/gate APIs, MMIO access, and the shared `imx_ccm_lock` when reset-capable slices need serialized writes.

## Integration Points
Used by i.MX7ULP and i.MX8ULP SoC clock drivers to materialize PCC slices from register addresses. Returning `NULL` for absent slices lets higher-level code skip unsupported blocks cleanly.

## Risks
The helper mixes resource allocation with hardware state normalization, so partial failures rely on careful local frees. Forcing gates off during initialization can surprise if firmware intentionally left a clock running; the code assumes the kernel should own the slice state.

## Test/Build Signals
Build signal is the exported `imx8ulp_clk_hw_composite()` symbol and internal use by ULP SoC drivers. Runtime signals are correct enable-plus-reset sequencing and the absence of `PCC PR is 0` surprises on expected slices.
