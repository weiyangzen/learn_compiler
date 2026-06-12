# Research: sources/linux/drivers/gpu/drm/exynos/exynos_mixer.c

## Purpose
`exynos_mixer.c` implements the Exynos HDMI mixer CRTC. It creates HDMI display planes, programs graphic and optional video-processor windows, handles shadow-register synchronization and vblank interrupts, validates/fixes modes, and coordinates runtime power with the HDMI pipe clock.

## Important APIs and Data Structures
- `struct mixer_context` owns DRM/DMA state, Exynos CRTC, three planes, flags, MMIO bases for mixer and VP, clocks, spinlock, version, IRQ, and scan value.
- `struct mixer_drv_data` selects mixer version, VP availability, and SCLK needs per compatible.
- `plane_configs` defines two RGB graphics planes and one optional VP YUV plane with Exynos plane capability flags.
- `mixer_crtc_ops` supplies Exynos CRTC callbacks for enable/disable, vblank, atomic begin/update/flush, plane disable, mode validation, and mode fixup.
- `vp_video_buffer()` and `mixer_graph_buffer()` are the main plane register programming paths.

## Control Flow
Probe allocates context, stores match-data flags, enables runtime PM, and registers the component. Bind initializes resources, registers DMA, creates supported planes, and creates an Exynos HDMI CRTC using the default plane. Runtime enable resumes clocks, enables the HDMI pipe clock, disables sync, resets mixer state, enables vblank interrupts if requested, resets windows/VP filters, commits scan/RGB format setup, enables sync, and marks the engine powered. Atomic updates wait for sync, disable sync, program each updated plane as graphic or VP registers, then atomic flush re-enables sync and delivers events. Vblank IRQ clears interrupt status and calls `drm_crtc_handle_vblank()` once shadow state is safe.

## Dependencies
The file depends on DRM fourcc and HDMI quantization helpers, Exynos CRTC/plane/framebuffer/DMA helpers, runtime PM, component and platform-device frameworks, clocks, IRQs, and register macros from `regs-mixer.h` and `regs-vp.h`.

## Integration Points
The mixer is the CRTC side of HDMI output and pairs with `exynos_hdmi.c` through `EXYNOS_DISPLAY_TYPE_HDMI` and the pipe-clock callback. It reuses `exynos_plane_init()` and common Exynos plane clipping/validation. VP formats use Samsung tiled modifiers and YUV planes; graphics planes use RGB formats with DRM blend properties.

## Risks
Synchronization is hardware-sensitive: updates rely on shadow registers, `MXR_STATUS_SYNC_ENABLE`, VP shadow update, and a 100 ms wait loop. Interlaced modes need special field addressing and can skip vblank handling until shadow state is synced. Plane programming is guarded by a spinlock, but higher-level sequencing depends on DRM atomic callbacks. Runtime resume error paths may leave earlier clocks enabled if later enables fail.

## Test and Build Signals
Build with Exynos mixer compatibles. Runtime signals include mode validation/fixup for SD/HD/VESA modes, vblank interrupt delivery, graphics plane alpha and zpos behavior, VP NV12/NV21 tiled and linear scanout, interlaced output, suspend/resume clock sequencing, and correct HDMI enable/disable ordering.
