# Research: sources/linux/drivers/xen/evtchn.c

## Purpose
This file implements `/dev/xen/evtchn`, a userspace interface for binding, receiving, acknowledging, notifying, and unbinding Xen event channels.

## Important APIs and Data Structures
`struct per_user_data` stores one file descriptor's bound channels, notification ring, wait queue, async queue, and optional domain restriction. `struct user_evtchn` tracks one port and its enabled/unbinding state. File operations include `evtchn_read()`, `evtchn_write()`, `evtchn_ioctl()`, `evtchn_poll()`, `evtchn_open()`, and `evtchn_release()`. Ioctls handle VIRQ, interdomain, unbound, static bind, unbind, notify, reset, and restrict-domid operations.

## Control Flow
Opening the device creates a per-file state object. Bind ioctls allocate or bind Xen ports, add them to an RB tree, grow the ring if needed, and register a late-EOI IRQ handler. Interrupts append the port number to the ring and wake readers; the channel stays disabled until userspace writes the port back, which calls `xen_irq_lateeoi()`. Release walks all bound channels, disables their IRQs, unbinds handlers, and frees the ring.

## Dependencies
The driver depends on Xen event-channel hypercalls, common event IRQ helpers, Linux miscdevice registration, RB trees, wait queues, fasync, poll, and userspace copy helpers.

## Integration Points
It is a direct consumer of `events_base.c` APIs: `bind_evtchn_to_irqhandler_lateeoi()`, `evtchn_make_refcounted()`, `evtchn_get()/put()` indirectly through users, `irq_from_evtchn()`, `unbind_from_irqhandler()`, and `notify_remote_via_evtchn()`. It exposes the kernel event-channel system to user processes and tooling.

## Risks
Ring overflow permanently reports `EPOLLERR`/`-EFBIG` until reset. The bind mutex serializes bind/unbind, but the interrupt path races with teardown and relies on the `unbinding` flag. Domain restriction is one-way per file descriptor. Userspace must acknowledge ports by writing them back, or late EOI channels remain masked. The source subset shows duplicated copy conditions in `evtchn_read()`, which should be watched as a build/readability risk.

## Test and Build Signals
Build signals include `CONFIG_XEN` and miscdevice support. Runtime signals include `/dev/xen/evtchn` registration, successful bind/read/write/notify/unbind ioctl cycles, blocking and nonblocking reads behaving correctly, poll/fasync wakeups on events, reset clearing overflow, and release closing all non-static ports.
