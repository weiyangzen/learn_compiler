# Research: sources/linux/drivers/clk/imx/clk-pfdv2.c

**Purpose**
- Implements the second-generation i.MX PFD block used on newer SoCs such as i.MX7ULP and i.MX8ULP.
- Adds valid-bit polling and more careful gating semantics around rate changes compared with the earlier PFD driver.

**Important APIs/Data Structures**
- `struct clk_pfdv2` stores the register, gate-bit index, valid-bit index, and fractional-field offset.
- A global `pfd_lock` serializes register updates shared by multiple PFDs in one register word.
- `imx_clk_hw_pfdv2()` configures per-SoC flags such as `CLK_SET_RATE_PARENT` for `IMX_PFDV2_IMX7ULP`.

**Control Flow**
- `clk_pfdv2_enable()` clears the gate bit under lock and then waits for the valid bit via `readl_poll_timeout()`.
- `clk_pfdv2_set_rate()` forces the PFD off if hardware says it is enabled, computes and clamps the new fraction, and writes it back under lock.
- `clk_pfdv2_determine_rate()` tries a small parent-rate set including 480 MHz, 528 MHz, and the current parent rate to minimize rounding error.

**Dependencies**
- Depends on `clk.h`, MMIO polling helpers, and the CCF framework.
- Used by SoC files such as `clk-imx8ulp.c`.

**Integration Points**
- Exported as `imx_clk_hw_pfdv2()` for reuse by SoC-specific clock-tree code.
- Works with parent PLL drivers that provide the input VCO/divided rate.

**Risks**
- The rate-setting path intentionally overrides software enable-count expectations when hardware is already on; that fixes assigned-clock scenarios but can surprise consumers expecting strict CCF ownership.
- The candidate parent-rate list in `determine_rate()` is partly heuristic, so uncommon parent frequencies may round less optimally.

**Test/Build Signals**
- Build signal is the exported symbol `EXPORT_SYMBOL_GPL(imx_clk_hw_pfdv2)`.
- Runtime validation is successful valid-bit polling after enable and stable output rates after assigned-clock or explicit rate changes.
