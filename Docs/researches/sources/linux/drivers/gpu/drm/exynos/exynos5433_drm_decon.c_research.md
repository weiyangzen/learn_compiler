# Research: sources/linux/drivers/gpu/drm/exynos/exynos5433_drm_decon.c

## Purpose
`exynos5433_drm_decon.c` implements the Exynos5433 DECON DRM CRTC component, supporting LCD/I80 trigger modes and DECON-TV HDMI-style output. It programs display timings, planes/windows, blending, interrupts, runtime PM clocks, and DMA registration.

## Important APIs/Data Structures
`struct decon_context` stores device/DRM pointers, DMA private data, CRTC, five planes/configs, MMIO base, sysreg regmap, clocks, IRQs, output type, first active window, vblank lock, and frame ID. Important callbacks live in `decon_crtc_ops`: enable/disable, vblank control, atomic begin/flush, plane update/disable, and mode validation.

## Control Flow
Probe allocates context, records output type from OF match data, gets clocks/MMIO/IRQs/sysreg, enables runtime PM, and adds the component. Bind initializes planes from `first_win` to `WINDOWS_NR`, creates an Exynos CRTC, clears channels, and registers DMA. Atomic enable resumes PM, enables pipe clocks, resets DECON, and commits mode timing/output registers. Plane updates write OSD coordinates, alpha, buffer addresses, stride, format, blending, and enable bits under shadow protection. IRQs handle frame done/vblank and TE-trigger software commands.

## Dependencies
It depends on Exynos DRM CRTC/plane/fb helpers, `regs-decon5433.h`, DRM blend/fourcc/vblank APIs, Linux clocks, regmap/syscon, IRQ, component framework, and runtime PM.

## Integration Points
Kconfig/Makefile include it under `DRM_EXYNOS5433_DECON`. It registers with the Exynos DRM component framework and DMA/IOMMU mapping helpers, and exposes LCD or HDMI output type to the CRTC layer.

## Risks
Timing and trigger setup differs for I80, RGB, and HDMI; wrong IRQ selection invalidates modes. Shadow protection and update sequencing are required to avoid scanning inconsistent plane state. The researched source contains a duplicated `vbp = vbp / 2 - 1;` line in interlaced handling.

## Test/Build Signals
Build with `CONFIG_DRM_EXYNOS5433_DECON`. Runtime signals include successful component bind, plane init, DMA registration, vblank IRQs, TE IRQ behavior, suspend/resume clock balance, and correct display on LCD/HDMI modes.
