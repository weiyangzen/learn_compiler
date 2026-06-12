# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_ddp_comp.c

## Purpose
This file implements the MediaTek Display Data Path component abstraction. It maps logical DDP component IDs to device types, alias IDs, and callback tables; supplies CMDQ-aware register write helpers; implements generic small block functions for dither/DSC/OD/postmask/UFOE; discovers possible CRTCs; and initializes component handles from device tree.

## Important APIs and Data Structures
`struct mtk_ddp_comp_dev` stores a component clock, MMIO base, and CMDQ register metadata for generic blocks. Public helpers are `mtk_ddp_write()`, `mtk_ddp_write_relaxed()`, `mtk_ddp_write_mask()`, `mtk_ddp_comp_get_id()`, `mtk_find_possible_crtcs()`, and `mtk_ddp_comp_init()`. `mtk_ddp_matches[]` binds each `DDP_COMPONENT_*` ID to an `enum mtk_ddp_comp_type`, alias ID, and `struct mtk_ddp_comp_funcs`.

## Control Flow
Register write helpers choose CMDQ packet writes when a packet is supplied and CMDQ is reachable, otherwise they perform direct MMIO. Component function tables delegate operations to block-specific drivers such as AAL, CCORR, COLOR, OVL, RDMA, DSI, DPI, and OVL adaptor. `mtk_find_possible_crtcs()` walks available main/ext/third paths across MMSYS instances and then connector routes to compute a possible CRTC mask. `mtk_ddp_comp_init()` resolves a device node to a platform device, assigns ID/functions, skips private generic setup for blocks with standalone drivers, and otherwise maps registers, gets a clock, optionally gets CMDQ reg metadata, and stores private data.

## Dependencies
The file depends on clocks, OF/platform lookup, MMSYS route data, CMDQ, DRM logging, `mtk_crtc.h`, `mtk_ddp_comp.h`, `mtk_disp_drv.h`, `mtk_drm_drv.h`, and `mtk_plane.h`.

## Integration Points
`mtk_crtc.c` uses `struct mtk_ddp_comp` callbacks to power, clock, configure, start, stop, connect, and drive layers. Display block drivers export the functions referenced by the callback tables. Main driver component discovery uses `mtk_ddp_comp_get_id()` and `mtk_ddp_comp_init()`.

## Risks
The match table is a central compatibility point; wrong alias IDs or callback tables can route a CRTC through the wrong hardware block. Generic components rely on direct MMIO and clock state stored as platform driver data. CMDQ and CPU write paths must remain semantically equivalent. Path availability skips OVL adaptor device nodes by design, a special case that must be preserved.

## Test and Build Signals
Build signals include core MediaTek DRM link success because many callbacks are cross-object references. Runtime signals include successful component init, no probe deferrals once devices exist, correct possible-CRTC masks for encoders, working dither/DSC/postmask/UFOE blocks, and CMDQ register writes when enabled.
