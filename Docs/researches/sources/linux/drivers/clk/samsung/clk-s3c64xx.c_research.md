# Research: sources/linux/drivers/clk/samsung/clk-s3c64xx.c

## Purpose
This file describes the complete common-clock topology for Samsung S3C6400 and S3C6410 SoCs. It supplies register offsets, parent-name tables, mux/divider/gate descriptors, PLL descriptors, alias mappings, and DT init entry points for those platforms.

## Important APIs/Data Structures
- Large static descriptor arrays built with Samsung helper macros: `s3c64xx_mux_clks`, `s3c64xx_div_clks`, `s3c64xx_gate_clks`, plus variant-specific arrays for S3C6400 and S3C6410.
- `s3c64xx_pll_clks` provides three PLL definitions consumed by generic Samsung PLL registration.
- `s3c64xx_clock_aliases`, `s3c6400_clock_aliases`, and `s3c6410_clock_aliases` preserve legacy `clkdev` names for platform drivers.
- `s3c64xx_clk_regs` and `s3c6410_clk_regs` list registers saved across suspend/resume via Samsung sleep helpers.

## Control Flow
`s3c64xx_clk_init()` is the main entry point. It maps the CMU register block when called from DT, allocates a `struct samsung_clk_provider`, optionally registers externally supplied fixed clocks for non-DT use, then registers PLLs, common clocks, and the per-SoC mux/divider/gate sets based on `is_s3c6400`.

After the clocks are registered, the function installs legacy aliases, enables sleep-state save/restore via `samsung_clk_sleep_init()`, publishes the provider with `samsung_clk_of_add_provider()`, and logs the resulting major clock rates. DT boot entry happens through `CLK_OF_DECLARE()` hooks for `"samsung,s3c6400-clock"` and `"samsung,s3c6410-clock"`.

## Dependencies
- Generic Samsung clock helpers from `clk.h` and `clk-pll.h`.
- Linux DT helpers such as `of_iomap()` and `CLK_OF_DECLARE`.
- Clock ID bindings from `dt-bindings/clock/samsung,s3c64xx-clock.h`.

## Integration Points
- Feeds its descriptor tables into shared Samsung registration functions in `clk.c`.
- Exposes the provider to DT consumers and also retains `clkdev` aliases for older non-DT drivers.
- Integrates suspend/resume preservation through the shared Samsung syscore save/restore path.

## Risks
- This file is table-heavy, so incorrect parent ordering or register offsets would silently distort the topology.
- The driver has dual DT and legacy non-DT paths; maintaining both increases risk around fixed external clock registration.
- Alias lists preserve legacy behavior but also create extra naming surface that can drift from the DT-centric clock tree.

## Test/Build Signals
- Successful boot should produce the final `pr_info()` summary with APLL/MPLL/EPLL/ARM rates.
- Registration failures would appear through generic Samsung helper error logs.
- There are no dedicated tests; validation comes from clock consumers, suspend/resume behavior, and DT probing on S3C64xx hardware.
