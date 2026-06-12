# Research: sources/linux/drivers/clk/imx/clk-pll14xx.c

**Purpose**
- Implements the PLL14xx family shared by modern i.MX parts, covering both integer `PLL_1416X` and fractional `PLL_1443X` variants.
- Provides table-driven and computed rate selection, lock handling, and safe bypass/reset sequencing.

**Important APIs/Data Structures**
- `struct clk_pll14xx` holds the MMIO base, PLL type, rate table pointer, and rate-table size.
- Exported descriptors `imx_1443x_pll`, `imx_1443x_dram_pll`, and `imx_1416x_pll` package common type/rate-table presets for SoC code.
- `struct imx_pll14xx_rate_table` entries describe `rate`, `mdiv`, `pdiv`, `sdiv`, and `kdiv`.

**Control Flow**
- `determine_rate` either selects a descending table entry for 1416x or computes an exact/best fractional configuration for 1443x.
- `set_rate` performs a fast path when only `sdiv` or `kdiv` changes, otherwise it enables bypass, asserts reset, rewrites divider registers, waits for lock, and exits bypass.
- `prepare` and `unprepare` simply power the PLL logic through the reset bit while respecting bypass/lock sequencing.

**Dependencies**
- Depends on generic CCF registration, MMIO polling, and helper macros from `clk.h`.
- Used by SoC-specific tree builders that pass one of the exported descriptor presets into `imx_dev_clk_hw_pll14xx()`.

**Integration Points**
- Supplies reusable PLL building blocks for i.MX8M-style clock trees and for DRAM-related consumers that need `CLK_GET_RATE_NOCACHE`.
- Keeps rate policy centralized so SoC files only describe topology and not per-PLL math.

**Risks**
- Correctness depends on hardware-specific bypass/reset timing and on the static rate-table contents for integer variants.
- Fractional search and glitch-free update logic assume the register layout and lock semantics match the documented PLL14xx behavior exactly.

**Test/Build Signals**
- Build signals are the exported preset structs and `EXPORT_SYMBOL_GPL(imx_dev_clk_hw_pll14xx)`.
- Runtime verification is stable lock acquisition, correct recalculated output rates, and successful parent-consumer bring-up after PLL retuning.
