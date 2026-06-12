# Research: sources/linux/drivers/clk/imx/clk-sscg-pll.c

**Purpose**
- Implements the SSCG PLL used on i.MX8M-class SoCs, including its multi-stage divider search and bypass behavior.
- Supports full rate determination, parent selection, and lock-aware programming for a PLL that can operate in no-bypass, stage-1-bypass, or full-bypass modes.

**Important APIs/Data Structures**
- `struct clk_sscg_pll_setup` captures the complete candidate solution: divider values, bypass mode, intermediate VCO frequencies, requested output, and current error.
- `struct clk_sscg_pll` stores the hardware register base plus the primary parent index and the parent indexes to use in the two bypass modes.
- `imx_clk_hw_sscg_pll()` is the exported constructor used by SoC tree builders.

**Control Flow**
- `clk_sscg_pll_determine_rate()` tries three strategies in order: direct bypass to the input clock, stage-1 bypass, and full two-stage PLL synthesis.
- The nested lookup helpers search divider combinations while enforcing stage-specific reference and VCO limits, keeping the best solution in `pll->setup`.
- `set_rate()` programs the bypass bits and divider fields from the cached setup, then waits for lock if the PLL is not fully bypassed.
- `get_parent()` and `set_parent()` reflect the currently selected bypass mode rather than a simple mux field.

**Dependencies**
- Depends on MMIO polling, bitfield helpers, and generic CCF plumbing from `clk.h`.
- Used by SoC-specific drivers such as `clk-imx8mq.c`.

**Integration Points**
- Acts as a reusable high-end PLL source for downstream muxes, dividers, and monitor clocks in i.MX8M-family trees.
- Encodes parent/bypass relationships so consumers can treat the SSCG PLL like a normal multi-parent CCF clock.

**Risks**
- The search space is large and policy-heavy; correctness depends on the divider search honoring all frequency limits from the hardware specification.
- `set_parent()` does not directly honor the caller's requested index; it reapplies the bypass mode computed during rate determination, so parent changes are tightly coupled to rate selection.
- `recalc_rate()` and lock behavior both depend on the bypass bits being in sync with the programmed divider state.

**Test/Build Signals**
- Build signal is the exported constructor `EXPORT_SYMBOL_GPL(imx_clk_hw_sscg_pll)`.
- Runtime confidence comes from successful lock acquisition, correct rate rounding, and stable downstream consumers after PLL reprogramming.
