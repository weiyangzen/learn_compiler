# Research: sources/linux/drivers/clk/mediatek/clk-mt8173-topckgen.c

## Purpose
Describes the SoC top clock generator block, including fixed roots, factor clocks, mux parents, and any composite outputs that act as upstream parents for the rest of the MediaTek subsystem clock tree.

## Important APIs/Data Structures
- `mtk_fixed_clk` tables: `fixed_clks`.
- `mtk_fixed_factor` tables: `top_divs`.
- `mtk_composite` tables: `top_muxes`.
- Clock descriptors: `topck_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt8173_topckgen` for `mediatek,mt8173-topckgen`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `topck_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8173-topckgen`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-mux.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8173-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m`, `syspll1_d2`, `syspll_d5`, `syspll1_d4`, `univpll_d5`, `univpll2_d2`, and 75 more.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8173-topckgen` obtain their provider data from `topck_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8173-topckgen` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
