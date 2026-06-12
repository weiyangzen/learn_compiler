# Research: sources/linux/drivers/clk/mediatek/clk-mt7988-apmixed.c

## Purpose
This file registers the MT7988 apmixedsys PLL provider. It defines the MT7988 PLL roots, including network, multimedia, audio, CPU, CCIPLL, USXGMII, and storage-related PLLs.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` defines twelve PLLs, including `netsyspll`, `mpll`, `mmpll`, `apll2`, `net1pll`, `net2pll`, `wedmcupll`, `sgmpll`, `arm_b`, `ccipll2_b`, `usxgmiipll`, and `msdcpll`.
- The local `PLL(...)` macro encodes MT7988-specific fields such as `pcw_chg_reg`, `pcw_chg_bit`, and explicit parent `"clkxtal"`.
- `clk_mt7988_apmixed_probe()` performs allocation, PLL registration, and provider publication.
- The driver is built in with `builtin_platform_driver()`.

## Control flow
Probe allocates onecell storage sized to the PLL array, registers all PLLs via `mtk_clk_register_plls()`, and publishes the provider through `of_clk_add_hw_provider()`. If provider registration fails, it explicitly unregisters the PLLs and frees the onecell data.

## Dependencies
The file depends on the MediaTek PLL framework, Linux OF/platform support, and the MT7988 clock binding header. It also includes OF address/device headers, although the probe path itself is simple and descriptor-driven around the PLL helper.

## Integration points
This provider is the root source for MT7988 top, infra, Ethernet DMA, SGMII, and ethwarp-related clocking. Parent names like `usxgmiipll`, `net1pll`, and `net2pll` are especially relevant to higher-bandwidth networking blocks.

## Risks
The MT7988 PLL descriptors carry more explicit change-register metadata than older families, so field-level mistakes can break rate-change behavior rather than only initial registration. Because the file is built in and root-level, regressions will affect many consumers and may appear very early in boot.

## Test and build signals
Signals include successful built-in probe, successful provider publication, and downstream resolution of the new MT7988 PLL parents by top/infra/networking providers. Stability in high-speed networking and storage clients is part of end-to-end validation.
