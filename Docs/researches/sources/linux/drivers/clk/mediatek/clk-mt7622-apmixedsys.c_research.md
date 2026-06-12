# Research: sources/linux/drivers/clk/mediatek/clk-mt7622-apmixedsys.c

## Purpose
This file registers the MT7622 apmixedsys clocks. It exports the PLL roots for CPU, system, Ethernet, audio, target, and SGMII domains plus a critical `main_core_en` gate.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` defines ARMPLL, MAINPLL, UNIV2PLL, ETH1PLL, ETH2PLL, AUD1PLL, AUD2PLL, TRGPLL, and SGMIPLL.
- `struct mtk_gate apmixed_clks[]` contains the always-critical `main_core_en` gate.
- `clk_mt7622_apmixed_probe()` performs explicit mapping, allocation, registration, and unwind.
- `clk_mt7622_apmixed_remove()` unregisters provider, gates, and PLLs.

## Control flow
Probe maps the register block, allocates managed onecell storage with `mtk_devm_alloc_clk_data()`, registers PLLs, registers the `main_core_en` gate, and publishes the OF clock provider. Failure after PLL registration unwinds the gates and PLLs explicitly. Remove deletes the provider and unregisters both gate and PLL sets.

## Dependencies
The implementation depends on `clk-gate.h`, `clk-mtk.h`, `clk-pll.h`, the MT7622 clock binding header, and Linux platform and OF APIs. It also depends on the MediaTek PLL helper supporting custom parent names, here defaulting most PLLs to `"clkxtal"`.

## Integration points
This provider feeds the MT7622 top clock generator and infra/peripheral leaf domains. The `main_core_en` gate is especially important because the main driver later explicitly enables it together with `armpll`.

## Risks
This file is more stateful than the simple descriptor-based drivers because it mixes managed allocation with explicit unregister paths. Since `main_core_en` is marked critical, mistakes around that gate affect much more than a leaf device. Parent and reset-bar parameters in the PLL descriptors are hardware-specific and easy to regress during refactors.

## Test and build signals
Signals include successful probe of both PLL and gate registration, successful `of_clk_add_hw_provider()` publication, and downstream resolution of PLL names like `eth1pll`, `aud1pll`, and `sgmipll`. Runtime stability of later MT7622 root-clock enable sequences also depends on this file being correct.
