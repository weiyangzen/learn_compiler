# Research: sources/linux/drivers/clk/mediatek/clk-mt8173-pericfg.c

## Purpose
Defines peripheral clock gates and muxes for the pericfg domain so UART, SPI, MSDC, and related peripheral consumers can request stable named clock IDs from a single provider.

## Important APIs/Data Structures
- `mtk_composite` tables: `peri_clks`.
- `mtk_gate` tables: `peri_gates`.
- `mtk_clk_rst_desc` tables: `clk_rst_desc`.
- Clock descriptors: `peri_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt8173_pericfg` for `mediatek,mt8173-pericfg`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `peri_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8173-pericfg`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `reset.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8173-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.
- The clock topology also depends on upstream parent names declared in this file, such as `clk26m`, `uart_sel`.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8173-pericfg` obtain their provider data from `peri_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.
- The same block also exports reset-controller behavior, so downstream drivers can couple reset sequencing with clock lookup at one DT node.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8173-pericfg` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
