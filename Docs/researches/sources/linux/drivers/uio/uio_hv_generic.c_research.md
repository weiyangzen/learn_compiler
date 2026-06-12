# Research: sources/linux/drivers/uio/uio_hv_generic.c

## Purpose
This file implements a generic UIO driver for Hyper-V VMBus devices. It exposes VMBus rings, interrupt/monitor pages, and for network devices send/receive buffers to userspace while using UIO for event notification and interrupt masking.

## Important APIs and Data Structures
`struct hv_uio_private_data` embeds `struct uio_info`, the `hv_device`, refcount, receive/send buffers, GPADLs, and map names. Important callbacks include `hv_uio_probe()`, `hv_uio_remove()`, `hv_uio_open()`, `hv_uio_release()`, `hv_uio_irqcontrol()`, `hv_uio_channel_cb()`, `hv_uio_rescind()`, and `hv_uio_new_channel()`. Map indices are defined by `enum hv_uio_map`.

## Control Flow
The module registers an `hv_driver` with dynamic IDs only. Probe allocates VMBus ring memory, configures ISR read mode, fills UIO info with custom IRQ handling, maps TX/RX rings, interrupt page, monitor page, and optionally NIC send/receive buffers with GPADLs, registers UIO, creates ring sysfs support, and stores driver data. Open on the first user installs rescind and subchannel callbacks and connects the ring; release disconnects on last close. Channel callbacks notify UIO events, and `irqcontrol` toggles interrupt masks for the primary channel and subchannels.

## Dependencies
The driver depends on Hyper-V VMBus internals, UIO core, vmalloc, network device IDs, memory barriers, GPADL APIs, and ring sysfs helpers from `../hv/hyperv_vmbus.h`.

## Integration Points
Users bind devices dynamically through the VMBus driver `new_id` mechanism. UIO exposes device resources, while VMBus still owns channel creation, rescind handling, GPADL setup, and ring connection/disconnection.

## Risks
The driver intentionally has no static ID table; incorrect dynamic binding can detach devices from normal kernel drivers. Probe creates some sysfs ring state early for compatibility, with documented userspace race considerations. Rescind sets `info.irq` to zero and unregisters the VMBus device, so userspace must tolerate `-EIO` style event shutdown. NIC buffer GPADL setup must be cleaned carefully on failures.

## Test and Build Signals
Build requires `CONFIG_UIO_HV_GENERIC`, Hyper-V support, and UIO core. Runtime signals include dynamic VMBus binding, UIO maps for rings and pages, successful ring connection on open, UIO events from channel callbacks, interrupt mask toggling via writes, subchannel ring sysfs creation, and clean GPADL/ring teardown on remove or rescind.
