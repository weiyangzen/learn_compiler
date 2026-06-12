# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_drv.h

## Purpose
This header declares the internal MediaTek display-block driver interface. It gathers function prototypes for AAL, CCORR, COLOR, dither, DPI, DSI, gamma, merge, OVL, OVL adaptor, RDMA, MDP RDMA, and padding blocks so `mtk_ddp_comp.c` and CRTC code can call block-specific implementations through callback tables.

## Important APIs and Data Structures
The header does not define major structures except by including `mtk_mdp_rdma.h` and `mtk_plane.h`; it declares a broad API surface for clocks, config, start/stop, vblank callbacks, layer configuration, color management, formats, blend modes, AFBC support, route connect/disconnect, DMA-device lookup, and mode validation. It also declares `mtk_dither_set_common()` as a shared dither helper.

## Control Flow
There is no executable flow. `mtk_ddp_comp.c` uses these prototypes to populate `struct mtk_ddp_comp_funcs`; `mtk_crtc.c` indirectly reaches them through component wrappers. Individual display-block source files implement the declared functions and are linked into `mediatek-drm.o`.

## Dependencies
The header depends on MediaTek CMDQ, MMSYS, mutex, MDP RDMA config, and plane state declarations. It also uses DRM mode/status and display mode types through included headers and consumers.

## Integration Points
This is the central declaration file tying display block implementations to the DDP component abstraction. It must remain synchronized with the object list in the Makefile and with function-table assignments in `mtk_ddp_comp.c`.

## Risks
The header is broad and compile-coupled: stale prototypes or missing implementations cause link failures in unrelated builds. Optional hardware blocks with SoC-specific availability make it easy to declare functions that are only valid when the matching object is compiled into the core module.

## Test and Build Signals
Successful `mediatek-drm` linkage is the strongest build signal. Runtime signals come from each block's callbacks being called through the DDP component table during CRTC enable, atomic plane updates, color-management updates, and output route changes.
