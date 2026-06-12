# Research: sources/linux/drivers/clk/mediatek/clk-mt6765-cam.c

## Purpose
This driver provides the MT6765 camera subsystem clock domain. It exposes gates for larb access, camera core logic, sensor interface, camera timing, camera SV blocks, and CCU support.

## Important APIs/Data Structures
The subsystem is encoded by `cam_cg_regs`, `cam_clks[]`, and `cam_desc`. All functional gates use `mtk_clk_gate_ops_setclr` and take `mm_ck` as their parent.

## Control Flow
`mtk_clk_simple_probe()` registers the domain selected by the `mediatek,mt6765-camsys` OF match. Removal is delegated to `mtk_clk_simple_remove()`.

## Dependencies
It depends on the shared gate layer, MT6765 camera dt-bindings, and the `mm_ck` factor clock exported by the MT6765 main clock driver.

## Integration Points
This is a leaf domain under the MT6765 multimedia tree, serving camera and sensor-related consumers. It relies on the main driver for upstream mux/rate selection while owning local gate enable sequencing.

## Risks
Because all gates share `mm_ck`, local issues are likely to be metadata or gate-polarity problems rather than parent-selection complexity. A single upstream `mm_ck` issue would, however, disable the whole camera domain.

## Test/Build Signals
Signals are straightforward: successful registration and working clock acquisition by camera clients. If every camera gate fails uniformly, checking the main `mm_ck` path is as important as checking this leaf.
