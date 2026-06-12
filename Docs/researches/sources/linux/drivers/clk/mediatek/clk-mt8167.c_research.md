# Research: sources/linux/drivers/clk/mediatek/clk-mt8167.c

## Purpose
Collects the top-level clock topology for this SoC family: fixed roots, derived factors, muxes, gates, and related descriptors are grouped here so a single driver can expose the main clock domains matched by `mediatek,mt8167-topckgen`, `mediatek,mt8167-infracfg`.

## Important APIs/Data Structures
- `mtk_fixed_clk` tables: `fixed_clks`.
- `mtk_fixed_factor` tables: `top_divs`.
- `mtk_composite` tables: `ifr_muxes`.
- `mtk_gate` tables: `top_clks`.
- `mtk_clk_divider` tables: `top_adj_divs`.
- Clock descriptors: `topck_desc`, `infra_desc`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `topck_desc`, `infra_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8167-topckgen`, `mediatek,mt8167-infracfg`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8167-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, OF matching and MMIO discovery.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m_ck`, `univpll_d24`, `dmpll_ck`, `gfmux_emi1x_sel`, `clk_null`, `mainpll_d11`, and 57 more.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8167-topckgen`, `mediatek,mt8167-infracfg` obtain their provider data from `topck_desc`, `infra_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The module description string contains a malformed `MTì8167` spelling, which does not affect behavior but is a small signal that file-local metadata has drifted.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8167-topckgen`, `mediatek,mt8167-infracfg` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
