# Research: sources/linux/drivers/clk/mediatek/clk-mt6735-topckgen.c

## Purpose
This file is the MT6735 top clock generator driver. It defines the SoC’s fixed clocks for otherwise undocumented sources, a large set of PLL-derived fixed factors, and the top-level mux graph that selects parents for buses, multimedia, storage, audio, SCP, display, and other system domains.

## Important APIs/Data Structures
Major structures are `topckgen_fixed_clks`, `topckgen_factors`, the many parent-name arrays, `topckgen_muxes[]`, and `topckgen_desc`. The driver uses `mtk_clk_simple_probe()` rather than custom logic, so most behavior is encoded in static metadata and the shared mux/gate framework.

## Control Flow
At probe time the OF match for `mediatek,mt6735-topckgen` selects `topckgen_desc`, then the common helper registers all fixed clocks, fixed factors, and mux clocks under one provider. The file’s logical control flow lives in the mux table: each mux entry specifies register offsets, set/clear/update registers, field widths, and gating positions for parent switching.

## Dependencies
It depends on `clk-mux.h`, `clk-mtk.h`, MT6735 topckgen dt-bindings, and PLL outputs from `clk-mt6735-apmixedsys.c`. A notable dependency is the use of several fixed clocks as placeholders for partially understood hardware sources.

## Integration Points
This is the root non-PLL topology for MT6735. Infrastructure, peripheral, image, video, and GPU leaf drivers all consume parent names defined here, so it is the critical upstream integration point for the rest of the MT6735 clock subtree.

## Risks
Some clocks are intentionally modeled with uncertain or zero-rate semantics, which is practical but signals incomplete hardware knowledge. That means future maintainers must be careful not to over-assume rate correctness just because the topology compiles and probes.

## Test/Build Signals
Successful provider registration and downstream resolution of mux parent names are the best signals. Because many later drivers depend on these names, wide-ranging probe failures across MT6735 subsystems usually implicate this topckgen metadata or the companion APMIXED PLL driver.
