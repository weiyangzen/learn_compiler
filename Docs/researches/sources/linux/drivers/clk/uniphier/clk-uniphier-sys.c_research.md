# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-sys.c

## Purpose
This file defines the main UniPhier system-clock topologies for multiple SoC generations. It is the largest UniPhier data file and describes PLL-derived fixed-factor clocks, gate clocks for major IP blocks, CPU gear clocks, and a small SoC-glue mux table.

## Important APIs/data structures
- Large macro families such as `UNIPHIER_LD4_SYS_CLK_SD`, `UNIPHIER_PRO5_SYS_CLK_NAND`, `UNIPHIER_LD11_SYS_CLK_AIO`, and `UNIPHIER_PRO4_SYS_CLK_USB3` that capture reusable per-feature topologies.
- Per-SoC `uniphier_clk_data[]` arrays:
  - `uniphier_ld4_sys_clk_data`
  - `uniphier_pro4_sys_clk_data`
  - `uniphier_sld8_sys_clk_data`
  - `uniphier_pro5_sys_clk_data`
  - `uniphier_pxs2_sys_clk_data`
  - `uniphier_ld11_sys_clk_data`
  - `uniphier_ld20_sys_clk_data`
  - `uniphier_pxs3_sys_clk_data`
  - `uniphier_nx1_sys_clk_data`
  - `uniphier_pro4_sg_clk_data`
- These descriptors encode fixed-factor, gate, mux, and CPU-gear clock types consumed by the core driver.

## Control flow
This file has no active runtime functions. The control flow is data-driven through `clk-uniphier-core.c`, which chooses the right array from OF match data and registers each descriptor in order.

The arrays describe deep clock trees: PLL roots feed fixed-factor derivative clocks, which then feed gates, muxes, or CPU-gear selectors. Some comments capture hardware constraints, such as always-enabled GIO paths or nonfunctional documented bits.

## Dependencies
- `clk-uniphier.h` macros and descriptor formats.
- Primitive registration helpers for fixed-factor, gate, mux, and CPU gear clocks.
- `clk-uniphier-core.c` compatible matching.

## Integration points
- This file supplies the match data for the `"socionext,uniphier-*-clock"` and `"socionext,uniphier-pro4-sg-clock"` compatibles in the core driver.
- CPU frequency selection on LD11/LD20/PXS3/NX1 uses the CPU gear descriptors defined here.
- MIO and peripheral tables often depend on base clocks named in these system tables (`uart`, `i2c`, `spi`, `usb2`, `spll`, etc.).

## Risks
- The file is heavily macro-driven and declarative, making small edits high-risk because a wrong register, index, or parent name can affect many SoCs.
- Some comments indicate hardware documentation mismatches; the data intentionally diverges from raw docs in places, so “cleanup” changes can easily reintroduce bugs.
- CPU gear definitions depend on the exact order of generated divider helper names like `cpll/2`, `spll/4`, etc.

## Test/build signals
- Build signal: all system clock compatibles in `clk-uniphier-core.c` resolve to arrays defined here.
- Runtime signal: onecell provider indices for major clocks such as UART, NAND, eMMC, USB, PCIe, SATA, and CPU gears originate from these arrays.
- Runtime signal: comments around always-enabled or nonfunctional bits are important validation hints when debugging hardware behavior.
