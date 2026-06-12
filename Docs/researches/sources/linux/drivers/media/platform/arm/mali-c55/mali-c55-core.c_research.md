# Research: sources/linux/drivers/media/platform/arm/mali-c55/mali-c55-core.c

## Purpose
`mali-c55-core.c` is the platform-driver core for the Mali-C55 ISP. It owns device probing/removal, register access, power management, IRQ handling, media framework registration, async sensor linking, hardware capability detection, ping/pong config-space handling, and media graph construction.

## Important APIs/Data Structures
- Register helpers: `mali_c55_write()`, `mali_c55_read()`, `mali_c55_update_bits()`, `mali_c55_ctx_write()`, `mali_c55_ctx_read()`, and `mali_c55_ctx_update_bits()`.
- Config helpers: `mali_c55_config_write()` copies the shadow context into ping/pong hardware config space, and `mali_c55_get_active_context()` returns the active context.
- Media setup helpers register/unregister TPG, ISP, resizers, capture nodes, params, stats, and links.
- `mali_c55_pipeline_ready()` gates ISP start until all required queues are streaming.
- `mali_c55_isr()` processes SOF, frame done, and output DMA interrupts.
- `mali_c55_probe()` and `mali_c55_remove()` implement platform lifecycle.

## Control Flow
Probe allocates `struct mali_c55`, maps MMIO, acquires clocks/resets, initializes reserved memory and vb2 DMA segment size, powers the ISP, checks hardware revision/capabilities, copies default ping config into the shadow context, enables runtime PM, registers media/V4L2 entities, then obtains the platform IRQ. Runtime resume powers on hardware and requests a threaded IRQ; suspend frees the IRQ and powers off.

The ISR reads and clears interrupt status. On ISP start it queues a frame-sync event, selects next capture buffers, computes the inactive ping/pong space, applies queued parameters into the shadow context, fills a stats buffer from the previous config, and swaps the next config into hardware. Plane-done interrupts complete capture buffers through capture helpers.

## Dependencies
The core depends on platform-device, OF/fwnode, reserved memory, clocks/resets, runtime PM, IRQ, iopoll, media-controller, V4L2 device/MC, and vb2 DMA-contig APIs. It depends heavily on all other Mali-C55 component files through `mali-c55-common.h`.

## Integration Points
- Device-tree compatible string is `"arm,mali-c55"`.
- Async notifier links a remote fwnode source to the ISP sink while preserving TPG fallback.
- Media links connect TPG/sensor to ISP, ISP to resizers/stats, params to ISP, and resizers to capture nodes.
- IRQ flow integrates capture buffer progression, params queue consumption, stats capture, and ISP SOF events.

## Risks
- The checked snapshot contains duplicated text: a repeated `goto err_unregister_media_device;` line and a repeated `if (ret) {` in power-on. The duplicate `if` is a compile blocker.
- `mali_c55_probe()` calls `mali_c55_media_frameworks_init()` before assigning `irqnum`; runtime PM can potentially interact with resume/IRQ setup ordering depending on when devices are opened.
- `mali_c55_remove()` frees context registers and deinitializes media frameworks but does not explicitly disable runtime PM or power off in the shown code.
- `mali_c55_config_write()` ignores `force_synchronous` and currently always CPU-copies the full config space.
- `mali_c55_pipeline_ready()` requires stats and params queues in addition to capture queues, so userspace must stream all of them or the ISP will not start.

## Test/Build Signals
No build was run for this report. Build should catch the duplicated syntax. Runtime signals should include probe on an `arm,mali-c55` node, clock/reset enable, capability read requiring pong config, media graph topology, async sensor binding, runtime suspend/resume IRQ request/free, and interrupt-driven completion of capture, params, and stats buffers.
