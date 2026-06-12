# Research: sources/linux/drivers/gpu/drm/exynos/exynos_drm_fimd.c

## Purpose
This file implements the Exynos/Samsung FIMD LCD display controller as a DRM CRTC provider. It manages display timing registers, window/plane programming, vblank and I80 command-mode triggering, DPI encoder attachment, runtime PM, clocks, sysreg routing, and component bind/unbind.

## Important APIs/data structures
- `struct fimd_driver_data` captures SoC-specific register offsets and capability flags such as shadow registers, video output control, MIC bypass, DP clock, hardware trigger, and BGR support.
- `struct fimd_context` stores device/DRM pointers, DMA private state, CRTC, five hardware planes, plane configs, clocks, MMIO, sysreg, cached control values, I80 state, wait queues, atomics, encoder, and optional DP clock wrapper.
- `fimd_crtc_ops` supplies the Exynos CRTC callbacks for enable/disable, vblank, atomic begin/flush/check, plane update/disable, and TE handling.
- `fimd_irq_handler()` handles frame or I80 interrupts, wakes waiters, updates triggering state, and reports vblank.

## Control flow
Probe reads device-tree properties, I80 timings, sysreg, clocks, registers, and IRQ, creates an optional DPI encoder, enables runtime PM, and adds a component. Bind initializes five Exynos planes, creates a CRTC using the default window, binds the DPI encoder if present, registers DMA, and configures optional DP pipe clock. Atomic check computes the closest clock divider and rejects impossible pixel clocks. Atomic commit programs timings and output mode; plane update writes buffer addresses, window geometry, size, pixel format, color key, and shadow paths. Atomic disable disables all windows, waits for vblank, turns off `VIDCON0`, and runtime-suspends.

## Dependencies
The file depends on DRM atomic CRTC and plane abstractions, local Exynos CRTC/plane/framebuffer/DPI/DMA helpers, Linux clocks, regmap/syscon, platform resources, IRQs, runtime PM, wait queues, and SoC display register definitions.

## Integration points
The master driver lists `fimd_driver` as an early component provider so encoders can find the LCD CRTC. DPI probing is embedded in FIMD probe. DSI command-mode TE events call into FIMD via `te_handler`. MIC and DSI rely on the CRTC `i80_mode` flag and output path. GEM/framebuffer code supplies DMA addresses for window scanout.

## Risks
SoC capability flags steer many register paths; incorrect match data can program wrong offsets or miss required sysreg bits. I80 triggering uses atomics to avoid overlapping triggers; broken vblank/TE handling can leave `triggering` set or page flips unreported. Plane programming assumes framebuffer pitch, format, and clipped rectangles have been validated by plane code. Runtime PM failures during atomic enable leave the context unsuspended flag already cleared.

## Test/build signals
Build coverage requires `CONFIG_DRM_EXYNOS_FIMD` and compatible register definitions. Runtime signals include successful CRTC and plane creation, accepted modes with valid pixel clock divider, vblank events, page flips on RGB and I80 panels, DPI panel enable, and suspend/resume clock transitions.
