# Research: sources/linux/drivers/clk/samsung/clk-exynos5420.c

## Purpose
This file is the top-level Exynos5420/Exynos5800 clock-controller implementation. It covers the shared Exynos5x clock tree, variant-specific overlays for 5420 and 5800, CPU/KFC clock policy, suspend handling, permanently enabled critical clocks, and the descriptor arrays used by the generic Exynos5 sub-CMU framework for power-domain clocks.

## Important APIs/data structures
- `enum exynos5x_soc` selects Exynos5420 vs Exynos5800 behavior.
- `enum exynos5x_plls` indexes the `exynos5x_plls` array.
- `exynos5x_clk_regs[]` and `exynos5800_clk_regs[]` feed suspend save logic for shared and 5800-specific registers.
- Many `PNAME(...)` arrays define the large shared parent graph for MPLL/BPLL, DISP, ISP, MAU, FSYS, PERIC, and top-bus paths.
- Declarative tables cover shared and variant-specific mux, divider, gate, fixed-rate, fixed-factor, PLL, and CPU clocks.
- `struct exynos5_subcmu_info` descriptors `exynos5x_disp_subcmu`, `exynos5x_gsc_subcmu`, `exynos5x_g3d_subcmu`, `exynos5x_mfc_subcmu`, `exynos5x_mscl_subcmu`, and `exynos5800_mau_subcmu` define the power-domain subsets registered later by `clk-exynos5-subcmu.c`.
- PLL rate tables such as `exynos5420_pll2550x_24mhz_tbl`, `exynos5422_bpll_rate_table`, `exynos5420_epll_24mhz_tbl`, and `exynos5420_vpll_24mhz_tbl` are selected dynamically.
- `exynos5420_cpu_clks[]` and `exynos5800_cpu_clks[]` define separate ARM/KFC divider policies.

## Control flow
Two DT entry points, `exynos5420_clk_init()` and `exynos5800_clk_init()`, both dispatch to `exynos5x_clk_init(np, soc)`. That common function maps the register block, stores the active SoC type, initializes a Samsung clock provider, and registers external oscillator clocks through the `samsung,exynos5420-oscclk` match table.

Initialization then applies runtime PLL-table selection. A 24 MHz `CLK_FIN_PLL` enables shared APLL/EPLL/KPLL/VPLL tables, while the BPLL table differs between Exynos5420 and later 5422/5800-style behavior. After that the function registers shared PLLs, fixed clocks, muxes, dividers, and gates, then overlays either the 5420-specific or 5800-specific tables and CPU clock definitions.

Power-management setup follows. The file installs extended sleep save logic for the shared register list, optionally adds extra 5800-only sleep-save registers, and passes the appropriate sub-CMU descriptor array to `exynos5_subcmus_init()`. Before publishing the provider it permanently enables `CLK_MOUT_SW_ACLK_G3D` and `CLK_MOUT_BPLL` to keep G3D internal buses and DRAM-related paths stable regardless of later gate state.

## Dependencies
- Samsung clock core, CPU-clock helpers, and Exynos5 sub-CMU support through `clk.h`, `clk-cpu.h`, and `clk-exynos5-subcmu.h`.
- Linux OF, MMIO, and clock headers.
- DT IDs from `dt-bindings/clock/exynos5420.h`.
- External oscillator lookup via a `samsung,exynos5420-oscclk` compatible.
- Runtime sub-CMU completion depends on `clk-exynos5-subcmu.c` and matching DT power-domain labels such as `DISP`, `GSC`, `G3D`, `MFC`, `MSC`, and `MAU`.

## Integration points
- Binds to `samsung,exynos5420-clock` and `samsung,exynos5800-clock`.
- Exposes the full Exynos5x clock namespace up to `CLKS_NR`.
- Supplies CPU cluster clock configuration for both ARM and KFC domains.
- Publishes sub-CMU descriptors for later power-domain registration of display, scaler, graphics, codec, scaler-compositor, and MAU clocks.
- Keeps two critical top-level clocks prepared and enabled to protect memory and graphics interconnect behavior.

## Risks
- The file merges two SoC variants plus sub-CMU metadata into one source, which makes regression risk high when changing shared tables or variant branches.
- Name-based parent relationships and variant-specific overlays are extensive; a misplaced entry can affect only one SoC and be hard to detect.
- The permanent `clk_prepare_enable()` calls are deliberate policy choices; removing or renaming those clocks could create subtle runtime breakage.
- Sub-CMU registration depends on external DT power-domain labels matching `pd_name` strings exactly.
- Suspend correctness depends on both the shared extended-save list and the variant-specific sub-CMU save masks being complete.

## Test/build signals
- Build-time registration is exposed through `CLK_OF_DECLARE_DRIVER(...)` for both compatibles.
- The presence of explicit suspend-save initialization and sub-CMU setup indicates this file is expected to survive both system sleep and power-domain cycling.
- There is no direct success log in the init path; practical validation is boot, clock-provider publication, CPU cluster operation, stable DRAM/G3D behavior, and successful sub-domain probes for DISP/GSC/G3D/MFC/MSCL/MAU.
