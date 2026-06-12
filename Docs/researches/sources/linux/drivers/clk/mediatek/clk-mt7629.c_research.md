# Research: sources/linux/drivers/clk/mediatek/clk-mt7629.c

## Purpose
This file is the main MT7629 root clock driver. It provides apmixed PLLs and gates, infracfg gates, top clock muxes/factors, pericfg clocks, and one explicit enable sequence for key core clocks.

## Important APIs and data structures
- `struct mtk_pll_data plls[]` describes the main PLL roots.
- `struct mtk_gate apmixed_clks[]`, `infra_clks[]`, and `peri_clks[]` define leaf gates inside the root driver.
- Large parent-name arrays plus `top_divs[]` and top composite/mux tables describe the root clock graph.
- `mtk_apmixedsys_init()`, `mtk_infrasys_init()`, `mtk_topckgen_init()`, and `mtk_pericfg_init()` are the per-compatible initialization helpers.
- `clk_mt7629_probe()` dispatches to the helper taken from OF match data.

## Control flow
`arch_initcall()` registers a single platform driver. At probe time `clk_mt7629_probe()` gets a function pointer from the OF match entry and dispatches to the correct init routine for apmixedsys, infracfg, topckgen, or pericfg. The apmixed path allocates onecell data, registers PLLs and gates, explicitly enables `CLK_APMIXED_ARMPLL` and `CLK_APMIXED_MAIN_CORE_EN` with `clk_prepare_enable()`, and then publishes the provider. The other init paths register their respective clock sets and publish providers for their nodes.

## Dependencies
The file depends on the MediaTek common gate, cpumux, PLL, and clock descriptor helpers, Linux platform and OF APIs, and the MT7629 clock binding header. It also includes `linux/clk.h` because it actively enables two clocks after apmixed registration.

## Integration points
This driver is the main parent source for MT7629 leaf domains such as Ethernet and HIF. The explicit enable of ARMPLL and `main_core_en` is an integration point with core bring-up rather than a pure provider action. Separate compatibles allow different DT nodes to reuse one translation unit while still publishing distinct providers.

## Risks
The explicit `clk_prepare_enable()` calls are the main unusual behavior: this file is not only describing clocks, it is forcing two of them on. That is sometimes necessary for boot stability, but it introduces lifecycle assumptions and makes probe side effects stronger than in descriptor-only drivers. Since the file multiplexes several providers, regressions in one section can be hidden inside an otherwise successful build.

## Test and build signals
Signals include successful compilation of all four init paths, successful provider publication for the four compatibles, and no failure in the explicit enable calls for ARMPLL and `main_core_en`. Runtime validation comes from later MT7629 Ethernet, HIF, and peripheral consumers resolving parent clocks without dependency loops.
