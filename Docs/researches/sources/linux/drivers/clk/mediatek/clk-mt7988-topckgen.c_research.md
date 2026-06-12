# Research: sources/linux/drivers/clk/mediatek/clk-mt7988-topckgen.c

## Purpose
Describes the SoC top clock generator block, including fixed roots, factor clocks, mux parents, and any composite outputs that act as upstream parents for the rest of the MediaTek subsystem clock tree.

## Important APIs/Data Structures
- `mtk_fixed_clk` tables: `top_fixed_clks`.
- `mtk_fixed_factor` tables: `top_divs`.
- `mtk_mux` tables: `top_muxes`.
- `mtk_composite` tables: `top_aud_divs`.
- Clock descriptors: `topck_desc`, `mcusys_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `topck_desc`, `mcusys_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt7988-topckgen`, `mediatek,mt7988-mcusys`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-mux.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mediatek,mt7988-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.
- The clock topology also depends on upstream parent names declared in this file, such as `top_xtal`, `net2pll_d2`, `mmpll_d2`, `net1pll_d5`, `net1pll_d5_d2`, `net2pll`, and 33 more.

## Integration Points
- Device-tree nodes matched by `mediatek,mt7988-topckgen`, `mediatek,mt7988-mcusys` obtain their provider data from `topck_desc`, `mcusys_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt7988-topckgen`, `mediatek,mt7988-mcusys` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
