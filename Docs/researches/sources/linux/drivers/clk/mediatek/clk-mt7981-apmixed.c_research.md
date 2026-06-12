# Research: sources/linux/drivers/clk/mediatek/clk-mt7981-apmixed.c

## Purpose
This file registers the MT7981 apmixedsys PLL provider. It defines the SoC PLL roots used by the MT7981 topckgen and downstream infrastructure/network drivers.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` defines ARMPLL, NET2PLL, MMPLL, SGMPLL, WEDMCUPLL, NET1PLL, MPLL, and APLL2.
- `clk_mt7981_apmixed_probe()` allocates onecell storage, registers PLLs, and publishes the provider.
- The driver is built in through `builtin_platform_driver()`, indicating it is expected early in boot.

## Control flow
Probe allocates a onecell container sized to the PLL array, registers all PLLs with `mtk_clk_register_plls()`, and then publishes the provider via `of_clk_add_hw_provider()`. On provider-registration failure it frees the onecell data but does not explicitly unregister the already-registered PLLs in this file-local path.

## Dependencies
The implementation depends on `clk-pll.h`, `clk-mtk.h`, Linux platform support, and the MT7981 clock binding header. The PLL descriptors assume the common MediaTek PLL helpers understand the MT7981-specific register layout and parent semantics.

## Integration points
Every other MT7981 clock-domain driver in this work item depends on PLL names defined here, including `mpll`, `mmpll`, `net1pll`, `net2pll`, `sgmpll`, and `apll2`. This file is therefore one of the root integration points for the entire MT7981 clock graph.

## Risks
The lack of explicit local PLL unregister on provider failure is a maintenance point to watch; it relies on broader framework behavior or the rarity of late failure. As with other root PLL providers, any mismatch in register fields or IDs affects many downstream providers at once. Being built in also means regressions surface early in boot.

## Test and build signals
Important signals are successful built-in probe, successful `of_clk_add_hw_provider()` publication, and downstream resolution of PLL parents by topckgen and infracfg. Booting far enough for network and infra consumers to probe is a practical end-to-end signal.
