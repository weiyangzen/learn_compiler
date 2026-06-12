# Research: sources/linux/drivers/clk/mediatek/clk-mt8135.c

## Purpose
Collects the top-level clock topology for this SoC family: fixed roots, derived factors, muxes, gates, and related descriptors are grouped here so a single driver can expose the main clock domains matched by `mediatek,mt8135-infracfg`, `mediatek,mt8135-pericfg`, `mediatek,mt8135-topckgen`.

## Important APIs/Data Structures
- `mtk_fixed_factor` tables: `top_divs`.
- `mtk_composite` tables: `top_muxes`, `peri_clks`.
- `mtk_gate` tables: `infra_clks`, `peri_gates`.
- `mtk_clk_rst_desc` tables: `clk_rst_desc`.
- Clock descriptors: `infra_desc`, `peri_desc`, `topck_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `infra_desc`, `peri_desc`, `topck_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8135-infracfg`, `mediatek,mt8135-pericfg`, `mediatek,mt8135-topckgen`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-pll.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8135-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m`, `syspll_d3`, `syspll_d4`, `syspll_d6`, `univpll_d5`, `univpll2_d2`, and 53 more.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8135-infracfg`, `mediatek,mt8135-pericfg`, `mediatek,mt8135-topckgen` obtain their provider data from `infra_desc`, `peri_desc`, `topck_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.
- The same block also exports reset-controller behavior, so downstream drivers can couple reset sequencing with clock lookup at one DT node.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.
- FHCTL coupling adds another coordination point: PLL definitions and FH companion metadata have to stay aligned or frequency-hopping capable PLLs will be registered inconsistently.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8135-infracfg`, `mediatek,mt8135-pericfg`, `mediatek,mt8135-topckgen` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
