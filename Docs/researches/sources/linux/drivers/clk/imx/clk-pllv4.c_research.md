# Research: sources/linux/drivers/clk/imx/clk-pllv4.c

**Purpose**
- Implements the PLLv4 block used by newer i.MX parts, including i.MX8ULP-specific register layouts and a 1 GHz range-based variant.
- Supports fractional output generation with integer multiplier plus numerator/denominator components.

**Important APIs/Data Structures**
- `struct clk_pllv4` stores the register base plus variant-specific offsets for configuration, numerator, and denominator registers.
- The implementation uses either a fixed valid multiplier table or a min/max multiplier range depending on `use_mult_range`.
- `imx_clk_hw_pllv4()` selects offsets and policy based on `enum imx_pllv4_type`.

**Control Flow**
- `determine_rate()` finds a legal multiplier, computes `mfn/mfd`, and rounds the result back into `req->rate`.
- `set_rate()` validates the multiplier, programs the multiplier field and fractional registers, and leaves enable sequencing to separate prepare/unprepare callbacks.
- `prepare()` sets the enable bit and waits for the valid/lock bit, while `unprepare()` clears the enable bit.

**Dependencies**
- Depends on MMIO polling, the CCF framework, and helper declarations from `clk.h`.
- Used prominently by i.MX8ULP clock-tree code.

**Integration Points**
- Works as the upstream PLL source for PFDv2 blocks, bus roots, and peripheral composites defined in SoC-specific files.

**Risks**
- Variant-specific register offsets are embedded in the constructor, so extending the file to new PLLv4 layouts requires care.
- The fractional path assumes the derived `mfn/mfd` pair is valid; `determine_rate()` guards one invalid case, but `set_rate()` trusts the caller's requested rate more directly.

**Test/Build Signals**
- Build signal is `EXPORT_SYMBOL_GPL(imx_clk_hw_pllv4)`.
- Runtime signals are lock acquisition, correct recalculated rates, and stable downstream clock consumers after rate programming.
