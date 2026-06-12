# Research: sources/linux/drivers/clk/mediatek/clk-mt7986-apmixed.c

## Purpose
This file registers the MT7986 apmixedsys PLL provider. It defines the PLL roots consumed by MT7986 topckgen, infracfg, and Ethernet domains.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` describes the MT7986 PLL set, including network, multimedia, audio, and MCU-oriented roots.
- `clk_mt7986_apmixed_probe()` allocates onecell data, registers PLLs, and publishes the provider.
- The driver is built in using `builtin_platform_driver()`.

## Control flow
Probe allocates onecell storage sized to the PLL table, registers all PLLs with `mtk_clk_register_plls()`, and publishes an OF provider. On provider-registration failure it unregisters the PLLs and frees the clock data before returning the error.

## Dependencies
Dependencies include `clk-pll.h`, `clk-mtk.h`, Linux platform support, and the MT7986 clock binding header. The file assumes the MediaTek PLL helper understands the MT7986 register conventions embedded in the local macro expansion.

## Integration points
Downstream MT7986 root and leaf providers use names exported here, especially `mpll`, `mmpll`, `net1pll`, `net2pll`, `wedmcupll`, `sgmpll`, and `apll2`. This file is therefore a root integration point for the MT7986 clock graph.

## Risks
As a built-in PLL provider, regressions surface very early and affect many subsystems simultaneously. PLL descriptors are hardware-specific and difficult to validate by inspection alone. The benefit over MT7981 is that this file does include explicit PLL unregister on late failure, which should be preserved.

## Test and build signals
Signals are successful built-in probe, successful provider publication, and downstream topckgen/infracfg providers resolving PLL parents. Broad boot success across storage, networking, and infra consumers indirectly validates this file.
