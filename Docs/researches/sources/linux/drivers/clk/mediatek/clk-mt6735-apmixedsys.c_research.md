# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-apmixedsys.c

## Purpose
This driver owns the MT6735 APMIXEDSYS PLL block. It registers the SoC’s ARM, main, universal, multimedia, storage, video, TV, and audio PLL outputs and publishes them as a onecell clock provider.

## Important APIs/Data Structures
The key definitions are the explicit PLL register-offset macros, the local `PLL(...)` table-construction macro, and the `apmixedsys_plls[]` array. Probe/remove are implemented by `clk_mt6735_apmixed_probe()` and `clk_mt6735_apmixed_remove()`.

## Control Flow
Probe maps the MMIO resource, allocates clock data with `mtk_devm_alloc_clk_data()`, stores it in driver data, registers the PLLs with `mtk_clk_register_plls()`, and publishes a managed OF clock provider with `devm_of_clk_add_hw_provider()`. Remove simply unregisters the PLLs because the managed allocation and provider teardown are devm-backed.

## Dependencies
The file depends on the generic MediaTek PLL framework, MT6735 apmixed dt-bindings, and a valid MMIO resource for the analog PLL registers. Several PLL entries mark special flags such as `PLL_AO` and `HAVE_RST_BAR`.

## Integration Points
This provider feeds the MT6735 top clock generator and therefore all downstream leaf domains. Its outputs, especially `mainpll`, `univpll`, `mmpll`, `msdcpll`, `vencpll`, `tvdpll`, `apll1`, and `apll2`, become parents for factors and muxes defined in `clk-mt6735-topckgen.c`.

## Risks
PLL metadata is foundational, so a wrong register offset or flag propagates through the full MT6735 clock tree. The driver mixes devm-managed resources with manual PLL unregistration, which is fine but worth preserving carefully if the probe path changes.

## Test/Build Signals
Build success depends on PLL helper availability and dt-binding consistency. Runtime signals are successful provider registration for `mediatek,mt6735-apmixedsys` and correct parent resolution by the topckgen driver.
