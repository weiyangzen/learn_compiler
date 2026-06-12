# Research: sources/linux/drivers/clk/samsung/clk-exynos5260.h

## Purpose
This header is the register map for Exynos5260 clock-management units. It centralizes MMIO offsets for all CMU blocks used by `clk-exynos5260.c`, letting that source describe its clock trees symbolically instead of embedding numeric offsets inline.

## Important APIs/data structures
- The file is entirely preprocessor definitions grouped by CMU domain:
  - `CMU_AUD`
  - `CMU_DISP`
  - `CMU_EGL`
  - `CMU_FSYS`
  - `CMU_G2D`
  - `CMU_G3D`
  - `CMU_GSCL`
  - `CMU_ISP`
  - `CMU_KFC`
  - `CMU_MFC`
  - `CMU_MIF`
  - `CMU_PERI`
  - `CMU_TOP`
- Within each group, macros consistently cover selector, enable, status, ignore, divider, gate-enable, IP-enable, PLL, and sometimes power-control or debug registers.
- Representative examples are `MUX_SEL_AUD`, `DIV_DISP`, `EGL_PLL_CON0`, `EN_IP_FSYS`, `G3D_PLL_LOCK`, `DIV_ISP`, `PWR_CTRL_KFC`, `MEDIA_PLL_CON0`, `EN_PCLK_PERI2`, and `MUX_SEL_TOP_PLL0`.

## Control flow
The header has no executable logic. Its effective control-flow role is compile-time indirection: `clk-exynos5260.c` includes it, then builds `*_clk_regs`, mux/divider/gate tables, and PLL descriptions using these symbolic offsets. That means any runtime access path in the implementation file ultimately depends on these macros resolving to the correct register addresses.

## Dependencies
- Used directly by `clk-exynos5260.c`.
- Assumes standard kernel preprocessing and integer literal semantics; no extra helper macros are defined here.
- The grouping and naming conventions mirror Samsung CMU concepts used by the generic Samsung clock framework.

## Integration points
- Supplies the MMIO offsets consumed by every `struct samsung_cmu_info` defined in `clk-exynos5260.c`.
- Bridges the SoC reference manual naming scheme into the Linux driver’s table-driven clock descriptions.
- Encodes both ordinary clock-control registers and some non-clock-adjacent control/status registers such as `PWR_CTRL`, `CLKSTOP_CTRL`, `DREX_FREQ_CTRL`, and `PAUSE`, which some domain clock code may preserve during suspend.

## Risks
- This header is a single point of truth for offset correctness; one bad macro can invalidate every clock table entry that references it.
- Domains reuse local register addresses like `0x0200` and `0x0800`, so mixing macros across domains would compile cleanly but target the wrong block.
- The file provides no type or range safety, so semantic mistakes are not caught until runtime.
- Since the implementation is table-driven, errors here propagate broadly and can look like data issues elsewhere rather than obvious header mistakes.

## Test/build signals
- Successful compilation of `clk-exynos5260.c` is the main immediate signal that symbol coverage is complete.
- The line count and domain grouping show the header is intended as a comprehensive SoC-local register catalog rather than an ad hoc subset.
- No standalone tests exist; validation is indirect through successful CMU registration and correct MMIO behavior at runtime.
