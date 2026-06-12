# Research: sources/linux/drivers/video/fbdev/pxafb.c

## Purpose
`pxafb.c` is the fbdev driver for Intel/Marvell PXA LCD controllers. It manages base framebuffer modes, palette and truecolor programming, DMA descriptors, LCD timing registers, controller power/state transitions, optional overlays, optional smart-panel command updates, cpufreq timing changes, PM suspend/resume, platform data and device-tree display parsing, and platform-driver registration.

## Important APIs/Data Structures
- `struct pxafb_info` from `pxafb.h` is the central private state: embedded base `fb_info`, device/clock/MMIO, DMA descriptor buffer, framebuffer memory, palette pointers, register shadows, controller state/work, completions, optional overlays/smart-panel/cpufreq state, regulators, callbacks, and machine info.
- `struct pxafb_dma_buff` and `struct pxafb_dma_descriptor` hold palette, command, and frame DMA descriptors.
- `struct pxafb_layer` and `struct pxafb_layer_ops` model optional overlay framebuffers.
- `pxafb_ops` provides base fbdev callbacks: IOMEM ops, check/set mode, pan, color register, and blank.
- `overlay_fb_ops` provides overlay open/release/check/set callbacks when `CONFIG_FB_PXA_OVERLAY` is enabled.
- Hardware register macros are imported from `"pxa3xx-regs.h"`; platform data comes from `<linux/platform_data/video-pxafb.h>`.

## Control Flow
- `pxafb_init()` parses optional boot/module options and registers the platform driver `pxa2xx-fb`.
- `pxafb_probe()` copies platform data or derives modes from OF graph display timings, applies command-line options, validates panel configuration, allocates/initializes `pxafb_info`, maps MMIO, allocates coherent DMA descriptor memory and framebuffer pages, requests IRQ, initializes smart-panel support, validates and sets the initial mode, registers fbdev, initializes overlays, registers cpufreq notifier, and enables the controller.
- Mode validation uses `pxafb_check_var()` with optional fixed-mode selection, bpp-to-register validation, pixel bitfield normalization, timing adjustment, alignment to 32-bit line boundaries, and resolution/virtual-y checks.
- `pxafb_set_par()` selects visual type, line length, palette size/cmap, and calls `pxafb_activate_var()`.
- `pxafb_activate_var()` computes parallel or smart-panel timing shadows, builds base DMA descriptors, constructs LCCR shadow registers, and schedules controller reenable when live hardware differs.
- State changes flow through `pxafb_schedule_work()` -> `pxafb_task()` -> `set_ctrlr_state()`, which serializes disable, enable, reenable, PM, and clock-change transitions with power callbacks, regulator control, clock enable/disable, and controller register programming.
- IRQ handling completes controller-disable, smart command, and overlay branch completions, then clears status.
- Remove path tears down overlays, cancels work, unregisters fbdev, disables controller, frees cmap, framebuffer pages, and DMA memory.

## Dependencies
- Linux fbdev core, platform driver/resource APIs, DMA coherent allocation, page allocation, clocks, IRQs, completions, mutex/workqueue/kthread/freezer, console lock, regulators, cpufreq, PM, OF graph/display timing helpers, and PXA CPU detection.
- Local headers `"pxafb.h"` and `"pxa3xx-regs.h"`.
- Platform data definitions from `<linux/platform_data/video-pxafb.h>`.

## Integration Points
- Registers platform driver `pxa2xx-fb` with OF compatibles `marvell,pxa270-lcdc`, `marvell,pxa300-lcdc`, and `marvell,pxa2xx-lcdc`.
- Accepts platform callbacks for LCD power and backlight power plus optional `lcd` regulator.
- Exposes base framebuffer and, when supported, additional overlay framebuffers named `overlay1` and `overlay2`.
- Exposes smart-panel helper functions `pxafb_smart_queue()` and `pxafb_smart_flush()` when configured.
- Uses cpufreq notifier to disable/recompute/re-enable LCD timing during frequency changes.

## Risks
- State transitions are subtle: incorrect ordering can leave clocks, panel power, backlight, or controller state inconsistent.
- Overlay memory allocation occurs after overlay framebuffer registration; failure paths unregister but require careful ordering.
- Smart-panel support uses a periodic kernel thread and command buffer flushes with timeouts.
- Pixel format handling supports many PXA-specific packed/unpacked/transparency combinations; invalid bitfields can produce rejected or surprising modes.
- Boot/module option parsing mutates the first mode and register bits directly, making bad options hardware-visible.
- Some cleanup paths rely on devm-managed resources while DMA/page/cmap resources are manually freed.
- Hardware timing helpers subtract one and require validated nonzero fields.

## Test/Build Signals
- Build matrix should cover base driver, `CONFIG_FB_PXA_OVERLAY`, `CONFIG_FB_PXA_SMARTPANEL`, `CONFIG_CPU_FREQ`, `CONFIG_PM`, `CONFIG_FB_PXA_PARAMETERS`, and `CONFIG_OF`.
- Probe tests should cover platform-data and OF-derived mode paths, missing/invalid resources, DMA allocation failure, IRQ failure, smart init failure, and register-framebuffer failure.
- Runtime checks include palette and truecolor updates, blank/unblank work scheduling, panning DMA branch update, suspend/resume, cpufreq transitions, overlay open/configure/disable, and smart-panel command completion.
- Useful debug signals are warnings from `pxafb_check_options()`, IRQ completions, controller-disable timeout behavior, and correct framebuffer registration for base/overlay devices.
