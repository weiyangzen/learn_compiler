# Research: sources/linux/drivers/clk/imx/clk-pfd.c

**Purpose**
- Implements the original i.MX PFD clock type used on platforms such as i.MX6.
- Exposes each fractional divider inside a shared PFD register as a separate `clk_hw`.

**Important APIs/Data Structures**
- `struct clk_pfd` stores the register base and the encoded PFD slot index.
- `clk_pfd_ops` provides `enable`, `disable`, `recalc_rate`, `determine_rate`, `set_rate`, and `is_enabled`.
- `imx_clk_hw_pfd()` is the exported constructor used by SoC clock-tree files.

**Control Flow**
- Enable and disable manipulate the slot-specific gate bit using the PFD register's SET/CLR aliases.
- Rate calculation and programming derive the fractional value from the standard `parent_rate * 18 / frac` formula, clamping `frac` to the supported 12..35 range.
- Registration allocates the descriptor, fills `clk_init_data`, and calls `clk_hw_register()`.

**Dependencies**
- Depends on generic CCF registration and plain MMIO access helpers.
- Consumed by SoC drivers that know the PFD register layout, such as `clk-imxrt1050.c`.

**Integration Points**
- Provides a reusable leaf clock implementation for the anatop portion of multiple i.MX clock trees.
- Exported as `imx_clk_hw_pfd` for other translation units.

**Risks**
- `recalc_rate()` assumes the hardware fraction field is nonzero; a malformed register image would yield an invalid divide path.
- There is no explicit hardware lock polling after rate changes, so correctness assumes the underlying PFD block updates synchronously enough for users.

**Test/Build Signals**
- Build signal is the exported symbol `EXPORT_SYMBOL_GPL(imx_clk_hw_pfd)`.
- Runtime verification is correct rate rounding and stable gated operation for PFD consumers.
