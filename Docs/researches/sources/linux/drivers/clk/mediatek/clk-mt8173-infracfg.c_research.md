# Research: sources/linux/drivers/clk/mediatek/clk-mt8173-infracfg.c

## Purpose
Defines clocks for the infrastructure or always-on control block, where gate bits, CPU or bus muxes, and sometimes reset-controller metadata live close to central interconnect logic.

## Important APIs/Data Structures
- `mtk_fixed_factor` tables: `infra_early_divs`.
- `mtk_composite` tables: `cpu_muxes`.
- `mtk_gate` tables: `infra_gates`.
- `mtk_clk_rst_desc` tables: `clk_rst_desc`.
- Registration entry points: probe `clk_mt8173_infracfg_probe()`, remove `clk_mt8173_infracfg_remove()`.
- DT match table: `of_match_clk_mt8173_infracfg` for `mediatek,mt8173-infracfg`.

## Control Flow
- This file has a two-phase lifecycle. `clk_mt8173_infra_init_early()` runs from `CLK_OF_DECLARE_DRIVER`, allocates a provisional onecell array, seeds every slot with `-EPROBE_DEFER`, registers `infra_early_divs[]`, and exposes an early provider for boot-time consumers.
- Later, `clk_mt8173_infracfg_probe()` either reuses that early container or allocates a fresh one, registers the gate table and CPU muxes, republishes the provider, and finally installs the reset controller described by `clk_rst_desc`.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`, `clk-cpumux.h`, `reset.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8173-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8173-infracfg` are backed directly by `infra_gates`, `infra_early_divs`, `cpu_muxes`, and downstream SoC drivers consume the resulting clock IDs through the common clock framework provider published here.
- The same block also exports reset-controller behavior, so downstream drivers can couple reset sequencing with clock lookup at one DT node.
- Because it registers both clocks and resets for the same infracfg block, downstream drivers can depend on this node for reset-controller service as well as clock lookups.

## Risks
- These tables define shared roots or routing decisions. A wrong parent name, mux width, gate bit, or reset offset can break multiple unrelated devices at once because many other drivers inherit clocks from this provider.
- The early-provider path increases statefulness: probe must be compatible with partially initialized clock-data arrays created before the platform driver runs.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful provider registration after the file-local probe sequence completes without hitting its explicit unwind labels.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
