# Research: sources/linux/drivers/clk/mediatek/clk-mt6795-mm.c

## Purpose
This file provides the MT6795 multimedia subsystem clock gates for MDP, display, DSI, DPI, and related MM engines. It is a leaf clock provider focused entirely on gate registration.

## Important APIs and data structures
- `struct mtk_gate_regs mm0_cg_regs` and `mm1_cg_regs` describe two register banks.
- `struct mtk_gate mm_gates[]` enumerates the MM0 and MM1 clocks, including SMI, MDP, DISP, DSI, and DPI paths.
- `struct mtk_clk_desc mm_desc` wraps the gate table for a generic platform-device probe flow.
- `clk_mt6795_mm_id_table[]` maps the non-OF platform device name to `mm_desc`.

## Control flow
The driver uses `mtk_clk_pdev_probe()` rather than OF simple probe. The platform device ID table carries the descriptor pointer in `driver_data`, and the generic helper registers the gate array and exposes the onecell provider. Remove is handled by `mtk_clk_pdev_remove()`.

## Dependencies
The implementation depends on `clk-gate.h`, `clk-mtk.h`, the MT6795 clock binding header, and the Linux platform-device ID mechanism. Parent clock names like `mm_sel`, `pwm_sel`, `dsi0_dig`, `dsi1_dig`, and `dpi0_sel` must already exist in the system.

## Integration points
This file sits downstream of the MT6795 top clock tree and upstream of display, MDP, and video-related functional drivers. The use of a platform-device ID table instead of only an OF match table suggests the block can be instantiated through board code or legacy platform-device creation patterns.

## Risks
The descriptor assumes the platform device name matches `clk-mt6795-mm`; if instantiation changes, probe will not find its descriptor. The block contains many high-fanout multimedia gates, so a bad parent name or ID mismatch can disable large parts of display/video operation while the clock driver itself still probes successfully.

## Test and build signals
Key signals are successful compilation of the large gate table, correct platform-device matching, and downstream display/video consumers resolving clocks like `mm_disp_rdma0` and `mm_dsi0_engine`. Since probe is generic, runtime failures often surface first in MM clients rather than in this driver.
