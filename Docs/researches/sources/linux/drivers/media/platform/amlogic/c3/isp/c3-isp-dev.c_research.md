# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-dev.c

## Purpose

This file is the platform-driver and top-level media-device glue for the Amlogic C3 ISP pipeline. It provides shared MMIO helpers, runtime power management, interrupt dispatch, async sensor/frontend binding, media graph construction, video-node registration, and probe/remove sequencing for the ISP core, resizers, capture devices, params output, and stats capture.

## Important APIs/Data Structures

- `c3_isp_read()`, `c3_isp_write()`, and `c3_isp_update_bits()` are exported within the driver as the common ISP register access layer.
- `c3_isp_irq_handler()` dispatches frame-end work to stats, params, and capture handlers and dispatches frame-reset work to core SOF event queuing.
- `c3_isp_media_register()` and `c3_isp_media_unregister()` own the `media_device` and `v4l2_device` lifecycle.
- `c3_isp_create_links()` wires resizers to capture devices, core to resizers, core to stats, and params to core.
- `struct c3_isp_info isp_info` names the clocks required by the C3 instance: `vapb` and `isp0`.

## Control Flow

- Probe allocates `struct c3_isp_device`, obtains OF match data, maps the named `isp` resource, gets the platform IRQ, obtains clocks, stores driver data, and enables runtime PM.
- It then registers the media/V4L2 devices, core subdevice, resizer subdevices, async notifier, IRQ handler, and finally video/meta nodes plus media links.
- Async notifier setup locates endpoint 0, adds the remote endpoint, creates immutable fwnode links from the bound upstream subdevice to the core sink, and registers subdev nodes on completion.
- IRQ handling reads and clears `ISP_TOP_RO_IRQ_STAT`, completes frame-end work before incrementing `frm_sequence`, and emits frame-sync on frame reset.
- Remove unwinds registered videos, notifier, core, resizers, media devices, and runtime PM.

## Dependencies

- Depends on platform resources named `isp`, one IRQ, and clocks declared in `c3_isp_info`.
- Uses Linux clock bulk APIs, runtime PM, platform device APIs, OF match data, and shared IRQ registration.
- Uses media controller, V4L2 device, V4L2 async notifier, V4L2 fwnode, and V4L2 subdev node registration APIs.
- Calls subsystem helpers implemented in sibling ISP files: core, resizers, captures, stats, and params.

## Integration Points

- Device tree integration uses compatible string `amlogic,c3-isp`, an endpoint graph for the upstream video source, an `isp` MMIO resource, and clocks matching `vapb`/`isp0`.
- Media graph integration builds immutable resizer-to-capture links and enabled links for core-to-resizer, core-to-stats, and params-to-core paths.
- Interrupt integration provides the synchronization point between hardware frames and vb2 buffers for capture, stats, and params queues.
- Runtime PM gates clock enable/disable around system and runtime suspend/resume, but streaming code in other files must ensure the device is active when needed.

## Risks

- `devm_request_irq()` is registered before video nodes, so an unexpected hardware interrupt before full queue setup would enter handlers that assume initialized substructures.
- The frame-end order is fixed as stats, params, captures, then sequence increment; changing it would alter userspace-visible sequence values.
- Async registration returns `-ENOTCONN` when endpoint 0 is absent, so DT graph omissions prevent the entire ISP driver from probing.
- Error paths are long and cross several subsystems; missed unregister calls would leave media entities or subdevs registered after partial probe failure.

## Test/Build Signals

- Build signal: the platform driver should bind under `module_platform_driver(c3_isp_driver)` and resolve all sibling ISP registration symbols.
- Probe signal: kernel logs should not show ioremap, clock, media registration, async notifier, IRQ, or video-node registration failures.
- Media graph signal: the registered media device model should be `c3-isp`, with core, three resizers, three capture nodes, stats, and params linked.
- Runtime signal: frame-end IRQs should complete queued stats/params/capture buffers and frame-reset IRQs should produce frame-sync events.
