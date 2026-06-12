# Research: sources/linux/drivers/virt/vboxguest/vboxguest_core.c

## Purpose

`vboxguest_core.c` implements the stateful core of the VirtualBox guest additions driver. It owns VMMDev guest initialization, host capability/event masks, memory balloon handling, heartbeat requests, per-open sessions, user ioctl dispatch, and interrupt event acknowledgement. The Linux PCI, misc-device, and input glue live outside this file; this file provides the common policy and host request sequencing used by that glue.

## Important APIs/Data Structures

- Public entry points are `vbg_core_init()`, `vbg_core_exit()`, `vbg_core_open_session()`, `vbg_core_close_session()`, `vbg_core_ioctl()`, `vbg_core_set_mouse_status()`, and `vbg_core_isr()`.
- `struct vbg_dev` and `struct vbg_session` are declared in `vboxguest_core.h` and are the central device/session state containers.
- Request payloads are VirtualBox VMMDev structures from `vmmdev.h`, allocated and submitted through `vbg_req_alloc()`, `vbg_req_perform()`, and `vbg_req_free()`.
- Event and capability masks are reference counted through `struct vbg_bit_usage_tracker`, allowing multiple sessions to request the same bit while reporting only the aggregate mask to the host.
- Ioctl helpers validate `struct vbg_ioctl_hdr` based packets and dispatch VMM requests, HGCM connect/disconnect/call operations, log writes, event waits, capability changes, balloon checks, and core-dump requests.

## Control Flow

Initialization in `vbg_core_init()` sets fixed event bits, initializes locks/workqueues/waitqueues/timers, preallocates request buffers, queries host version/features, reports guest info, resets event filters and capabilities, clears mouse status, optionally initializes guest mappings and heartbeat, then reports the driver as active. Cleanup reverses host-visible state, stops heartbeat and balloon work, frees guest mappings and preallocated requests, and reports inactive status.

Event flow starts in `vbg_core_isr()`, which checks the VMMDev MMIO event indicator, acknowledges host events, accumulates pending events under `event_spinlock`, wakes event and HGCM waiters, schedules balloon work, and forwards mouse-position events to `vbg_linux_mouse_event()`. User wait ioctls consume only events permitted for that session, taking acquired capability mode into account.

Session flow starts with `vbg_core_open_session()` allocating per-open state. `vbg_core_close_session()` disconnects outstanding HGCM clients, clears session event filters, releases acquired/set guest capabilities, and frees the session.

## Dependencies

This file depends on Linux memory allocation, vmap, workqueue, timer, waitqueue, spinlock, mutex, and page APIs. It depends on `vboxguest_utils.c` for request allocation/submission, HGCM calls, logging, and VBox status conversion. It depends on `vmmdev.h` for host protocol layouts and `vboxguest_version.h` for reported guest additions version fields. It calls the Linux-wrapper hook `vbg_linux_mouse_event()` declared in `vboxguest_core.h`.

## Integration Points

- Called by the PCI probe/remove path in `vboxguest_linux.c`.
- Services `/dev/vboxguest` and `/dev/vboxuser` ioctls after the Linux wrapper has copied user buffers into kernel memory.
- Exports host event semantics to user sessions and host request semantics to VirtualBox guest userland.
- Integrates with the Linux input path indirectly by setting mouse status and triggering mouse event processing.
- Integrates with host memory pressure through the VirtualBox balloon protocol rather than the generic virtio balloon driver.

## Risks

- Host request ordering and rollback matter. Event filters and guest capabilities update shared host state; failures must roll back per-session reference counts unless cleanup is already in progress.
- Async HGCM operations interact with interrupt wakeups. Missed `VMMDEV_EVENT_HGCM` handling could strand callers.
- Balloon inflation allocates many pages and tells the host their physical addresses; partial allocation or host errors must free pages correctly.
- Guest mapping reservation deliberately ignores failure, but cleanup leaks mapping memory if the host refuses the unmap notification.
- Ioctl permission checks must keep user sessions from issuing privileged VMMDev request types or spoofing requestor identity.

## Test/Build Signals

Build coverage requires the VirtualBox guest driver objects and headers to compile together, including `vboxguest_core.h`, `vmmdev.h`, `linux/vboxguest.h`, and `linux/vbox_utils.h`. Runtime signals are successful PCI probe, `/dev/vboxguest` and `/dev/vboxuser` operation, host version reporting, event wait/wakeup behavior, absolute mouse updates, successful HGCM connect/call/disconnect, and clean module unload without leaked balloon pages or live timers/work items.
