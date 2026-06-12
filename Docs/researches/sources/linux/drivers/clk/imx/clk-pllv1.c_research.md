# Research: sources/linux/drivers/clk/imx/clk-pllv1.c

**Purpose**
- Implements the legacy PLLv1 rate calculator used on older i.MX generations such as i.MX1, i.MX21, i.MX27, and related parts.
- This driver is read-mostly: it exposes the PLL output rate but does not implement prepare or retuning operations.

**Important APIs/Data Structures**
- `struct clk_pllv1` stores the MMIO base and the specific `enum imx_pllv1_type`.
- Helper predicates such as `is_imx1_pllv1()` and `mfn_is_negative()` capture variant-specific interpretation of the MFN field.
- `imx_clk_hw_pllv1()` is the constructor that registers the hardware clock.

**Control Flow**
- `clk_pllv1_recalc_rate()` reads the PLL register fields, normalizes `mfi`, decodes signed or unsigned `mfn` depending on SoC type, and evaluates the documented PLLv1 formula.
- Registration only wires the `recalc_rate` op into the CCF and leaves the rest of clock control to platform code or hardware defaults.

**Dependencies**
- Depends on `clk.h` and plain MMIO helpers.
- Used by older i.MX clock-tree code that only needs a CCF-visible rate source.

**Integration Points**
- Acts as a foundational clock source for legacy clock trees that build dividers and gates on top of the PLL output.

**Risks**
- The MFN sign handling is variant-specific and subtle; mistakes here produce plausible but wrong frequencies.
- The lack of `set_rate` and power-management hooks means the object is useful mainly for rate reporting, not full control.

**Test/Build Signals**
- The constructor compiles as a standalone reusable helper with no module wrapper in this file.
- Runtime confidence is limited to rate readback matching known hardware configurations.
