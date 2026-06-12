# Research: sources/linux/drivers/clk/imx/clk-imx6sll.c

## Purpose
This file defines the i.MX6SLL clock tree. It follows the common i.MX6 pattern of building PLL/PFD sources in `anatop`, then CCM mux/divider/gate clocks, but it is tailored to the smaller i.MX6SLL peripheral set and includes a post-init bus reparenting sequence to raise AXI while keeping AHB within limits.

## Important APIs/data structures
- `static struct clk_hw **hws` and `static struct clk_hw_onecell_data *clk_hw_data`: `clk_hw` export table for `IMX6SLL_CLK_*`.
- Divider tables `post_div_table` and `video_div_table`.
- Shared counters `share_count_audio`, `share_count_ssi1`, `share_count_ssi2`, and `share_count_ssi3` used by `imx_clk_hw_gate2_shared`.
- `imx6sll_clocks_init(struct device_node *ccm_node)`: sole initializer, bound by `CLK_OF_DECLARE_DRIVER`.
- Constructors from `clk.h` and core CCF such as `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_busy_divider`, `imx_clk_hw_busy_mux`, and `clk_hw_register_divider_table`.

## Control flow
The initializer allocates the onecell registry, installs a dummy clock, and obtains fixed DT inputs `ckil`, `osc`, and external `ipp_di0/1`. It maps the i.MX6SLL anatop block, explicitly clears PLL bypass bits through register writes, registers PLL bypass-source muxes, PLLs, bypass muxes, primary gated outputs, optional USB PHY gates, PFDs, PLL4/PLL5 post-dividers, and basic fixed-factor clocks.

It then maps the CCM block and creates the SoC clock hierarchy: top-level step and PLL1 switch muxes, AXI/periph/periph2 selectors, audio/display muxes, busy bus muxes for `periph` and `periph2`, dividers for AHB/IPG/UART/USDHC/SSI/SPDIF/LCDIF/EPDC, busy dividers for ARM/MMDC/AXI/AHB, LDB fixed-factor helpers, LDB selectors, and the CCGR gate set.

At the end, the file masks MMDC handshake updates with `imx_mmdc_mask_handshake(base, 0)`, validates the registry, installs the OF provider, registers UART clocks, temporarily lowers AHB to 99 MHz, performs a two-step `periph` reparenting sequence through `periph_clk2` and `periph_pre` to move the bus source to `pll2_bus`, and then restores AHB to 132 MHz.

## Dependencies
- Common clock framework and DT/MMIO kernel headers.
- Clock IDs from `dt-bindings/clock/imx6sll-clock.h`.
- Internal helper layer in local `clk.h`.
- Optional USB PHY critical-gate behavior gated by `CONFIG_USB_MXS_PHY`.
- DT-provided fixed clocks `ckil`, `osc`, `ipp_di0`, and `ipp_di1`.

## Integration points
- Exports clocks to DT users through `of_clk_add_hw_provider`.
- Registers UART aliases through `imx_register_uart_clocks()`.
- Shared CCGR entries intentionally back multiple logical clocks: `extern_audio`, `spdif`, `spdif_gclk`, and each SSI pair of core/IPG clocks.
- The file seeds the default bus topology after registration, so many downstream consumers inherit the final AXI/AHB relationship without explicit DT assignments.

## Risks
- The post-init bus retuning depends on a careful order: lower AHB first, route `periph` through a safe temporary parent, then move `periph_pre`, then restore AHB. Reordering that sequence risks transient overspeed on AHB.
- PLL bypass bits are manipulated directly before clock objects are registered, which is hard to validate from the common clock framework alone.
- The file assumes DT-supplied external display inputs exist where referenced; missing or mismatched names degrade integration rather than failing at compile time.
- Shared gates mean incorrect refcount usage in consumers can affect unrelated logical audio clocks that sit on the same hardware enable bits.

## Test/build signals
- Registration path is tied to boot with `CLK_OF_DECLARE_DRIVER(imx6sll, "fsl,imx6sll-ccm", imx6sll_clocks_init)`.
- Structural checks are `imx_check_clk_hws`, `WARN_ON`, and the fact that post-init rate/parent transitions complete without explicit error handling.
- Runtime confidence comes from successful early boot plus correct AHB/AXI behavior after the reparent sequence and successful probe of UART, USDHC, LCDIF, EPDC, USB, and audio consumers.
- There are no local tests in the file; effective verification is build coverage plus hardware boot logs and clock consumer bring-up.
