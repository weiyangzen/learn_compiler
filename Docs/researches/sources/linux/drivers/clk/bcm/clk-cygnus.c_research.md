# Research: sources/linux/drivers/clk/bcm/clk-cygnus.c

## Purpose
This file provides the SoC-specific descriptor layer for Broadcom Cygnus clocks built on the iProc framework. It declares the PLL, channel, and ASIU layouts for several Cygnus clock domains and binds them to the generic iProc setup helpers.

## Important APIs/data structures
- Register-description macros such as `REG_VAL`, `AON_VAL`, `SW_CTRL_VAL`, `ASIU_DIV_VAL`, `RESET_VAL`, `DF_VAL`, `VCO_CTRL_VAL`, `ENABLE_VAL`, and `ASIU_GATE_VAL`.
- `struct iproc_pll_ctrl` definitions for `genpll`, `lcpll0`, `mipipll`, and `audiopll`.
- `struct iproc_clk_ctrl` channel arrays for each PLL domain.
- `mipipll_vco_params[]`: explicit VCO parameter table for the MIPI PLL.
- `asiu_div[]` and `asiu_gate[]`: ASIU divider and gate descriptors.
- Early setup callbacks like `cygnus_genpll_clk_init()`, `cygnus_mipipll_clk_init()`, and `cygnus_asiu_init()` registered through `CLK_OF_DECLARE()`.

## Control flow
Each compatible node encountered during early OF scanning dispatches to a tiny init wrapper. The wrapper selects the relevant static descriptor set and forwards it to the proper shared helper: `iproc_armpll_setup()` for the ARM PLL, `iproc_pll_clk_setup()` for the PLL and channel families, or `iproc_asiu_setup()` for the ASIU clocks. The actual registration and runtime clock ops live in the shared iProc implementation files; this source contributes only the Cygnus-specific register layout and policy metadata.

## Dependencies
- Shared iProc clock helpers declared in `clk-iproc.h`.
- DT binding channel IDs from `dt-bindings/clock/bcm-cygnus.h`.
- Early OF clock registration via `CLK_OF_DECLARE()`.

## Integration points
- Encodes all Cygnus register-field knowledge locally while reusing generic iProc registration logic.
- Supplies specialized flags such as `IPROC_CLK_PLL_HAS_NDIV_FRAC`, `IPROC_CLK_NEEDS_READ_BACK`, `IPROC_CLK_PLL_USER_MODE_ON`, and `IPROC_CLK_PLL_CALC_PARAM` that influence generic helper behavior.
- Separately describes always-on, ASIU-gated, and audio-specific PLL domains so DT nodes can be initialized independently.

## Risks
- The correctness of the entire Cygnus clock tree depends on these register-field descriptors matching hardware bit layouts exactly.
- Descriptor flags materially change generic-helper behavior, so a wrong flag can cause subtle runtime misprogramming even if offsets are correct.
- Because the runtime logic is elsewhere, debugging issues requires correlating this descriptor file with the shared iProc implementation.

## Test/build signals
- Build signal: compilation validates the descriptor structures against the iProc helper interfaces and DT binding enums.
- Boot signal: each Cygnus-compatible clock node should trigger the correct `CLK_OF_DECLARE()` wrapper and publish clocks early.
- Functional signal: PLL channels, ASIU clocks, and the audio/MIPI-specific domains should report plausible rates and gating behavior according to the static descriptors.
