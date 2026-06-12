# Research: sources/linux/drivers/gpu/drm/qxl/qxl_irq.c

## Purpose
This file installs and handles QXL shared PCI interrupts, wakes waiters for host events, queues release garbage collection, and schedules monitor-configuration work.

## Important APIs/data structures
- `qxl_irq_handler()` reads and clears `ram_header->int_pending`, updates counters, wakes wait queues, and re-enables the interrupt mask.
- `qxl_client_monitors_config_work_func()` calls the display-side monitor config reader.
- `qxl_irq_init()` initializes wait queues, work items, counters, requests the IRQ, and sets `QXL_INTERRUPT_MASK`.

## Control flow
The handler atomically exchanges pending interrupts with zero. Display interrupts wake display waiters and queue garbage collection. Cursor and I/O command interrupts wake their wait queues. Error interrupts increment an error counter and warn. Client monitor config interrupts schedule work. The handler restores the interrupt mask and notifies the device through the update IRQ port.

## Dependencies
The file depends on PCI IRQs, DRM logging, QXL RAM header interrupt fields, wait queues, workqueues, and display/command helpers declared in `qxl_drv.h`.

## Integration points
`qxl_device_init()` calls `qxl_irq_init()` after reset and before memslot setup requiring async I/O. Ring push paths wait on the wait queues initialized here. Debugfs reads the counters maintained here.

## Risks
`request_irq()` failure returns `1` rather than a negative errno, which may be less informative to callers. Error interrupts only warn and count; reset recovery is marked TODO. Handler correctness depends on host-shared `int_pending` and `int_mask` semantics.

## Test/build signals
Runtime signals include increasing debugfs IRQ counters, command/cursor waiters waking, release garbage collection after display interrupts, and hotplug behavior after client monitor config interrupts.
