# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-dtg.c

## Purpose
`dcss-dtg.c` drives the DCSS display timing generator and blender-facing channel timing registers. It converts a `videomode` into DTG display bounds, context-loader trigger lines, vblank trigger lines, and per-plane screen coordinates. It also owns DTG interrupt handling for context-load kicks and vblank status.

## Important APIs/Data Structures
The central private object is `struct dcss_dtg`, which stores the MMIO base, context-loader handle, current context id, enable state, display upper-left offsets, cached `control_status`, alpha state, and the `ctxld_kick` IRQ. Public entry points include `dcss_dtg_init()`, `dcss_dtg_exit()`, `dcss_dtg_sync_set()`, `dcss_dtg_plane_pos_set()`, `dcss_dtg_plane_alpha_set()`, `dcss_dtg_enable()`, `dcss_dtg_shutoff()`, `dcss_dtg_ch_enable()`, `dcss_dtg_vblank_irq_enable()`, and `dcss_dtg_ctxld_kick_irq_enable()`.

## Control Flow
Initialization allocates the DTG object, maps the DTG register range, seeds default foreground alpha to 255, and requests the named `ctxld_kick` IRQ with `IRQF_NO_AUTOEN`. Register writes go through `dcss_dtg_write()`, which writes directly only before the block is in use and always queues writes through `dcss_ctxld_write()`. Mode setup programs total display bounds, active display bounds, single-buffer and double-buffer context-load triggers, vblank line interrupt, and context-load line interrupt. Plane updates translate DRM plane coordinates into DTG channel top/bottom coordinates using the cached active display origin. Enabling sets `DTG_START` and applies alpha mode; shutting off writes the control register directly and clears `in_use`.

## Dependencies
The file depends on `dcss-dev.h` for `struct dcss_dev`, context-loader APIs, `dcss_readl()`, `dcss_writel()`, and `dcss_update()`. It uses platform IRQ lookup, Linux clock APIs through `dcss->pix_clk`, and DRM format metadata for alpha decisions.

## Integration Points
`dcss-plane.c` calls per-channel position, alpha, and enable APIs during atomic plane updates. CRTC code outside this work item uses vblank and context-load IRQ controls and calls `dcss_dtg_sync_set()` during modesets. The context loader is a hard integration point: most writes are staged for DCSS context switching, while IRQ line 0 kicks context loading.

## Risks
The timing formulas contain several `- 1` offsets; off-by-one changes can shift active video, vblank, or context-load triggers. `dcss_dtg_global_alpha_changed()` only considers channel 0, matching the implementation but making alpha behavior asymmetric. `dcss_dtg_ch_enable()` indexes a three-entry channel map without bounds checks. Context-load IRQ enable state is manually cached, so missed disable paths could leave an IRQ enabled after shutdown.

## Test/Build Signals
Build coverage requires `CONFIG_DRM_IMX_DCSS` context where `dcss-dev.h` exports the referenced DTG prototypes. Runtime signals include successful `ctxld_kick` IRQ acquisition, pixel clock rate logs from `dcss_dtg_sync_set()`, vblank event delivery through line 1, and visible plane placement/alpha behavior after atomic commits.
