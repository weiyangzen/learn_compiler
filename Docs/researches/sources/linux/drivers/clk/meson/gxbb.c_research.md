# Research: sources/linux/drivers/clk/meson/gxbb.c

## Purpose
This file is the main clock controller description for GXBB and GXL SoCs. It defines a very large static clock tree covering PLLs, MPLLs, fixed-factor derivatives, composite peripheral clocks, video/display clocks, and the top-level provider metadata used by the Meson common clock utilities.

## Important APIs/data structures
- `struct clk_regmap`: primary representation for register-backed clocks across PLL, mux, divider, and gate stages.
- `struct meson_clk_pll_data`: describes PLL control fields such as enable, multiplier, divider, lock, reset, fractional fields, parameter tables, and optional init register sequences.
- `struct meson_clk_mpll_data`: used for MPLL fractional divider outputs.
- `struct clk_fixed_factor`: models derived fixed division stages like `fclk_div[2/3/4/5/7]_div`.
- `struct reg_sequence`: used for silicon-specific PLL initialization sequences such as `gxbb_gp0_pll_init_regs` and `gxl_gp0_pll_init_regs`.
- `gxbb_hw_clks[]` and `gxl_hw_clks[]`: sparse ID-to-hardware tables for the two supported compatible strings.
- `struct meson_clkc_data gxbb_clkc_data` and `gxl_clkc_data`: shared probe payloads handed to `meson_clkc_syscon_probe()`.

## Control flow
1. The file statically models clock sources first: fixed PLL, HDMI PLL, system PLL, GP0 PLL, and MPLL-related roots.
2. It builds layered derivatives such as fixed-factor `fclk_div*` clocks and then gate/mux/divider composites for subsystems like MPEG, NAND, SD/eMMC, VPU, VDEC, HDMI, audio, and video encoders.
3. GXBB and GXL diverge where hardware differs, notably HDMI PLL DCO layout and GP0 PLL fractional/init handling; separate clock objects and hardware clock arrays capture those differences.
4. The bottom of the file binds `amlogic,gxbb-clkc` and `amlogic,gxl-clkc` to different `meson_clkc_data` tables.
5. The `gxbb_clkc_driver` uses `meson_clkc_syscon_probe()`, which fetches the parent syscon regmap, registers every non-NULL `clk_hw`, and publishes an OF clock provider.

## Dependencies
- Internal Meson clock blocks: `clk-regmap.h`, `clk-pll.h`, `clk-mpll.h`, `vid-pll-div.h`, `meson-clkc-utils.h`.
- Kernel frameworks: platform driver core, common clock framework, regmap/syscon, module infrastructure.
- DT binding IDs: `dt-bindings/clock/gxbb-clkc.h`.
- Firmware/DT parent names: `"xtal"`, and globally registered intermediate clocks referenced by `clk_parent_data`.

## Integration points
- Consumers obtain clock handles via IDs defined in `gxbb-clkc.h` and served by `meson_clk_hw_get()`.
- The file depends on the shared syscon-backed probe path in `meson-clkc-utils.c`.
- Display/video subsystems interact indirectly with clocks marked `CLK_GET_RATE_NOCACHE`, acknowledging that other drivers may program the same hardware registers.
- Boot firmware and earlier stages matter because many clocks are read-only views or assume established PLL state.

## Risks
- Hardware complexity is high: many clocks are chained through multiple mux/divider/gate stages, so an incorrect parent or flag can propagate rate errors widely.
- Comments identify known limitations, including GXL HDMI divider encoding quirks and cross-driver register ownership for HDMI/display PLLs.
- Some clocks use global name-based parent fallback rather than direct `clk_hw` pointers, which is more fragile during refactoring.
- Sparse arrays and SoC-specific variants make ID mismatches easy to introduce if binding headers or arrays drift out of sync.
- A number of clocks are marked critical or use `CLK_SET_RATE_PARENT`, so rate changes can cascade into platform stability issues.

## Test/build signals
- Build signals: this driver exercises most Meson clock helper types; successful compilation implies the PLL, MPLL, regmap, and video divider helper headers stay API-compatible.
- Probe signal: driver bind should succeed only when a parent syscon node exposes the HHI register block.
- Runtime signal: DT clock consumers for GXBB/GXL should resolve IDs from the respective hardware tables; display/video paths are especially sensitive.
- Maintenance signal: comments around `CLK_GET_RATE_NOCACHE`, critical clocks, and silicon-specific divider tables indicate areas that need regression testing after changes.
