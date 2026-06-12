# Research: sources/linux/drivers/clk/samsung/clk-exynos5260.c

## Purpose
This file implements the Exynos5260 clock tree as a set of separate CMU providers rather than one monolithic controller. It contains per-domain clock descriptions for AUD, DISP, EGL, FSYS, G2D, G3D, GSCL, ISP, KFC, MFC, MIF, PERI, and TOP, each registered independently from its own device-tree compatible string.

## Important APIs/data structures
- Per-domain `CLKS_NR_*` constants define the clock-ID span for each CMU block.
- Shared PLL rate tables `pll2550_24mhz_tbl` and `pll2650_24mhz_tbl` are reused by multiple domain PLL declarations.
- Each CMU section follows a common pattern:
  - `*_clk_regs[]` lists MMIO registers saved by the Samsung CMU core.
  - `PNAME(...)` arrays encode parent options for muxes.
  - `*_mux_clks[]`, `*_div_clks[]`, `*_gate_clks[]`, optional `*_pll_clks[]`, and sometimes `fixed_rate_clks[]`.
  - A `struct samsung_cmu_info` such as `aud_cmu`, `disp_cmu`, `mif_cmu`, `peri_cmu`, or `top_cmu`.
  - A tiny `exynos5260_clk_<domain>_init()` wrapper that calls `samsung_cmu_register_one()`.
- The TOP CMU is the hub that defines common fixed-rate PHY clocks and many shared mux/divider outputs used by other domains.
- Domain registration relies entirely on `samsung_cmu_register_one(np, &domain_cmu)`.

## Control flow
There is no single master init function. Instead, each CMU domain has its own `CLK_OF_DECLARE(...)` hook. When the kernel encounters a DT node such as `samsung,exynos5260-clock-aud` or `samsung,exynos5260-clock-top`, the corresponding init wrapper runs and hands the domain’s `struct samsung_cmu_info` to `samsung_cmu_register_one()`.

Within each domain descriptor, the Samsung CMU helper registers PLLs first when present, then muxes, dividers, gates, fixed clocks, and the save-register list defined by `clk_regs`. The source file’s repeated pattern makes the per-domain topology explicit while keeping control flow shallow: almost all behavior is data-driven through the `samsung_cmu_info` bundles rather than handwritten probe logic.

The TOP CMU is especially important because it introduces display/audio PLLs, PHY fixed-rate clocks, and shared outputs like bus, display, ISP, FSYS, and PERI sources that child domains consume by name. Other CMUs such as MIF, EGL, KFC, and G3D add their own PLL blocks and then expose their local mux/divider/gate hierarchy.

## Dependencies
- Local register-map header `clk-exynos5260.h`.
- Samsung clock helper headers `clk.h` and `clk-pll.h`.
- Device-tree IDs from `dt-bindings/clock/exynos5260-clk.h`.
- The Samsung CMU helper implementation behind `samsung_cmu_register_one()`.
- DT must provide one node per Exynos5260 clock domain with the exact compatible strings referenced by the `CLK_OF_DECLARE` macros.

## Integration points
- Integrates with many DT compatibles, including:
  - `samsung,exynos5260-clock-aud`
  - `samsung,exynos5260-clock-disp`
  - `samsung,exynos5260-clock-egl`
  - `samsung,exynos5260-clock-fsys`
  - `samsung,exynos5260-clock-g2d`
  - `samsung,exynos5260-clock-g3d`
  - `samsung,exynos5260-clock-gscl`
  - `samsung,exynos5260-clock-isp`
  - `samsung,exynos5260-clock-kfc`
  - `samsung,exynos5260-clock-mfc`
  - `samsung,exynos5260-clock-mif`
  - `samsung,exynos5260-clock-peri`
  - `samsung,exynos5260-clock-top`
- Cross-domain integration is mostly name-based: one CMU exports clock names like `dout_aclk_peri_aud`, `mout_bustop_pll_user`, or PHY clocks that other domains use as parents.
- The TOP domain acts as the major rendezvous point for shared buses, display, ISP, FSYS, and peripheral source clocks.

## Risks
- Because the implementation is split across many DT nodes, missing one compatible or probing domains in an unexpected order can leave parent names unresolved.
- The file is almost entirely declarative; a typo in any parent string or bitfield silently corrupts a clock path and may surface only in a downstream peripheral.
- Cross-domain dependencies are implicit by string name, not typed references, so refactoring names is risky.
- Shared PLL tables are reused across domains, which is efficient but means one incorrect rate table affects several independent clock providers.
- TOP-domain fixed-rate clock values and parent choices are foundational; errors there would cascade into DISP, ISP, FSYS, and PERI timing.

## Test/build signals
- Each domain has a dedicated `CLK_OF_DECLARE(...)` registration site, which is the main compile-time signal that the file is wired into early boot.
- `struct samsung_cmu_info` instances provide explicit `clk_regs` save lists, indicating these domains participate in the Samsung generic suspend infrastructure.
- The file contains no runtime logging or self-tests; validation is successful kernel build plus working domain probes and functional peripherals across all registered CMUs.
