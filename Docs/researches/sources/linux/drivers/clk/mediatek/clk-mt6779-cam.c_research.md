# Research: sources/linux/drivers/clk/mediatek/clk-mt6779-cam.c

## Purpose
This driver provides the MT6779 camera subsystem gate domain. It exposes clocks for three larbs, camera core logic, timing generation, sensor interface, multiple camera SV blocks, CCU, and a fake-engine test clock.

## Important APIs/Data Structures
The main local structures are `cam_cg_regs`, `cam_clks[]`, and `cam_desc`. All gates use `mtk_clk_gate_ops_setclr`, and every entry is parented by `cam_sel`.

## Control Flow
Probe is simple and descriptor-driven through `mtk_clk_simple_probe()` matched on `mediatek,mt6779-camsys`. Removal uses the paired common helper.

## Dependencies
It depends on shared gate registration code, MT6779 camera dt-bindings, and the `cam_sel` parent provided by the MT6779 top-level clock tree.

## Integration Points
This leaf domain sits directly beneath the MT6779 camera top mux. Camera and sensor drivers depend on it to translate the selected camera source into usable local enables.

## Risks
The uniform parent simplifies topology, but any issue in `cam_sel` disables the entire domain. The file’s internal logic is minimal, so most realistic bugs come from wrong gate IDs, names, or bit shifts.

## Test/Build Signals
Healthy signals are successful provider registration and clean camera-client clock lookups. A full-camera-domain failure typically points to the shared `cam_sel` path or to a systemic gate-registration issue.
