# Research: sources/linux/drivers/clk/mediatek/clk-mt8186-infra_ao.c

## Purpose
Defines clocks for the infrastructure or always-on control block, where gate bits, CPU or bus muxes, and sometimes reset-controller metadata live close to central interconnect logic.

## Important APIs/Data Structures
- `mtk_gate` tables: `infra_ao_clks`.
- Clock descriptors: `infra_ao_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt8186_infra_ao` for `mediatek,mt8186-infracfg_ao`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `infra_ao_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8186-infracfg_ao`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8186-clk.h`, `dt-bindings/reset/mt8186-resets.h`.
- Kernel framework dependencies visible in this file include platform-device registration.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8186-infracfg_ao` obtain their provider data from `infra_ao_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.
- The same block also exports reset-controller behavior, so downstream drivers can couple reset sequencing with clock lookup at one DT node.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The file marks some clocks as `CLK_IS_CRITICAL`, which means an incorrect edit can accidentally make a boot-critical path switchable or disableable.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8186-infracfg_ao` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
