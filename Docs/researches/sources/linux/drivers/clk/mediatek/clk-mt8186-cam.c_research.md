# Research: sources/linux/drivers/clk/mediatek/clk-mt8186-cam.c

## Purpose
Provides subsystem-local gate clocks for the block described by MediaTek MT8186 Camera clocks driver. The file is table-driven: register layouts and gate descriptors are declared statically and then handed to the generic MediaTek clock probe path.

## Important APIs/Data Structures
- `mtk_gate` tables: `cam_clks`, `cam_rawa_clks`, `cam_rawb_clks`.
- Clock descriptors: `cam_desc`, `cam_rawa_desc`, `cam_rawb_desc`.
- Registration entry points: probe `mtk_clk_simple_probe()`, remove `mtk_clk_simple_remove()`.
- DT match table: `of_match_clk_mt8186_cam` for `mediatek,mt8186-camsys`, `mediatek,mt8186-camsys_rawa`, `mediatek,mt8186-camsys_rawb`.

## Control Flow
- The driver uses `mtk_clk_simple_probe()`, so runtime flow is almost entirely descriptor-driven: the DT match table selects `cam_desc`, `cam_rawa_desc`, `cam_rawb_desc`, and the common helper registers the clocks described there for compatibles `mediatek,mt8186-camsys`, `mediatek,mt8186-camsys_rawa`, `mediatek,mt8186-camsys_rawb`.
- Removal is handled by `mtk_clk_simple_remove()`, which means provider teardown follows the same ordering implied by probe and the descriptor dependencies.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8186-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8186-camsys`, `mediatek,mt8186-camsys_rawa`, `mediatek,mt8186-camsys_rawb` obtain their provider data from `cam_desc`, `cam_rawa_desc`, `cam_rawb_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.

## Risks
- This is a gate-focused driver, so the main risks are wrong status bit mappings, incorrect parent names, or exposing a gate that firmware expects to remain running.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8186-camsys`, `mediatek,mt8186-camsys_rawa`, `mediatek,mt8186-camsys_rawb` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
