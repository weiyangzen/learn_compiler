# Research: sources/linux/drivers/clk/mediatek/clk-mt8183.c

## Purpose
Collects the top-level clock topology for this SoC family: fixed roots, derived factors, muxes, gates, and related descriptors are grouped here so a single driver can expose the main clock domains matched by `mediatek,mt8183-infracfg`, `mediatek,mt8183-mcucfg`, `mediatek,mt8183-pericfg`, `mediatek,mt8183-topckgen`.

## Important APIs/Data Structures
- `mtk_fixed_clk` tables: `top_fixed_clks`.
- `mtk_fixed_factor` tables: `top_divs`.
- `mtk_mux` tables: `top_muxes`.
- `mtk_gate` tables: `top_clks`, `infra_clks`, `peri_clks`.
- `mtk_clk_rst_desc` tables: `clk_rst_desc`.
- Clock descriptors: `infra_desc`, `mcu_desc`, `peri_desc`, `topck_desc`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `infra_desc`, `mcu_desc`, `peri_desc`, and 1 more, and the common helper registers the clocks described there for compatibles `mediatek,mt8183-infracfg`, `mediatek,mt8183-mcucfg`, `mediatek,mt8183-pericfg`, `mediatek,mt8183-topckgen`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-mux.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8183-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m`, `syspll_d2_d4`, `syspll_d7`, `osc_d4`, `mmpll_d7`, `syspll_d3`, and 53 more.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8183-infracfg`, `mediatek,mt8183-mcucfg`, `mediatek,mt8183-pericfg`, `mediatek,mt8183-topckgen` obtain their provider data from `infra_desc`, `mcu_desc`, `peri_desc`, `topck_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.
- The same block also exports reset-controller behavior, so downstream drivers can couple reset sequencing with clock lookup at one DT node.
- It also wires a MFG clock mux notifier into the top-level descriptor, which lets GPU-related clock switching react to the same mux metadata exported by this file.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.
- This file also installs a MFG mux notifier through `clk_mt8183_reg_mfg_mux_notifier()`, so changes to the mux table can affect both normal parent selection and notifier registration semantics.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8183-infracfg`, `mediatek,mt8183-mcucfg`, `mediatek,mt8183-pericfg`, `mediatek,mt8183-topckgen` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
