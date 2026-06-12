# Research: sources/linux/drivers/gpu/drm/exynos/exynos7_drm_decon.c

## Purpose
`exynos7_drm_decon.c` implements the Exynos7/Exynos7870 DECON DRM CRTC component. It programs display timing, two hardware windows, framebuffer DMA addresses, pixel formats, vblank handling, runtime PM clocks, and optional DPI encoder integration.

## Important APIs/Data Structures
`struct decon_data` captures SoC-specific register layout shifts and buffer base offsets. `struct decon_context` stores device/DRM/DMA state, CRTC, two planes/configs, clocks, MMIO regs, IRQ flags, I80 mode, vblank wait queue, SoC data, and optional encoder. `decon_crtc_ops` provides atomic enable/disable, vblank control, begin/flush, and plane operations.

## Control Flow
Probe reads OF match data, detects `i80-if-timings`, maps registers, gets clocks, requests either lcd_sys or vsync IRQ, initializes wait state, probes DPI, enables runtime PM, and adds the component. Bind clears channels, registers DMA, initializes planes, creates an LCD CRTC, and binds DPI if present. Atomic enable resumes PM, resets/configures DECON, restores vblank if needed, and commits timing. Plane update protects shadow registers, writes buffer start/size/offset, OSD coordinates/alpha, format, color key for nonzero windows, triple buffering, enable bits, and update trigger.

## Dependencies
It depends on Exynos DRM CRTC/plane/fb helpers, `regs-decon7.h`, DRM vblank/fourcc/framebuffer APIs, OF timing helpers, clocks, component framework, and runtime PM.

## Integration Points
Included under `DRM_EXYNOS7_DECON`; DP support can depend on this CRTC via Kconfig. The driver registers DMA mappings with Exynos DRM and may bind an Exynos DPI encoder.

## Risks
SoC layout differences are encoded in `struct decon_data`; wrong match data corrupts register programming. Vblank wait timeout hides missed interrupts during channel clearing. The researched source contains an extra closing brace after `decon_atomic_enable()`, a likely compile signal.

## Test/Build Signals
Build with `CONFIG_DRM_EXYNOS7_DECON` and Exynos7870 match coverage. Runtime signals include vblank IRQs, wait queue wakeups, channel clear, correct burst length on small buffers, DPI bind/unbind, and balanced clock runtime PM.
