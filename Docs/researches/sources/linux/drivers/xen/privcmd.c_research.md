# Research: sources/linux/drivers/xen/privcmd.c

## Purpose
This file implements the Xen `privcmd` misc device, the privileged userspace gateway used by toolstacks to issue selected Xen hypercalls, map foreign guest memory, acquire hypervisor resources, and optionally wire eventfds into Xen interrupt or I/O request paths. It also registers the companion hypercall-buffer device exported from `privcmd.h`.

## Important APIs and Data Structures
The public surface is `xen_privcmd_fops`, with `open`, `release`, `mmap`, and `unlocked_ioctl`. `struct privcmd_data` stores the per-file target-domain restriction. The ioctl dispatcher handles `IOCTL_PRIVCMD_HYPERCALL`, `MMAP`, `MMAPBATCH`, `MMAPBATCH_V2`, `DM_OP`, `RESTRICT`, `MMAP_RESOURCE`, `IRQFD`, `IOEVENTFD`, and ACPI GSI lookup. Mapping helpers use `struct mmap_gfn_state`, `struct mmap_batch_state`, `privcmd_vm_ops`, and unpopulated pages from `xen_alloc_unpopulated_pages()`. Eventfd support uses `struct privcmd_kernel_irqfd`, `struct privcmd_kernel_ioeventfd`, `struct privcmd_kernel_ioreq`, and `struct ioreq_port`.

## Control Flow
Module init exits outside Xen, restricts non-initial domains through xenstore unless `unrestricted` is allowed, registers `/dev/xen/privcmd`, registers the hypercall-buffer misc device, then initializes irqfd state. `privcmd_open()` waits for restriction discovery and snapshots `target_domain`. Ioctls copy user structs, enforce the stored domid restriction, then either call a hypercall directly, pin user pages for `dm_op`, map foreign GFNs/MFNs into a `privcmd` VMA, or set up eventfd callbacks. VMA close tears down auto-translated foreign mappings and returns unpopulated pages. Module exit unwinds eventfd registrations and misc devices.

## Dependencies
The file depends on Xen hypercall, memory, HVM dm_op, ioreq, event channel, grant/page, balloon, xenbus, security lockdown, ACPI Xen GSI, Linux mm/VMA, user-copy, eventfd, SRCU, workqueue, and miscdevice APIs. `privcmd.h` supplies external fops/device declarations for the buffer device.

## Integration Points
Xen control tools use the misc device to manage guests and device-model operations. `xenbus` supplies target-domain restriction for non-dom0 guests. `xen_alloc_unpopulated_pages()` backs foreign mappings on auto-translated guests. `HYPERVISOR_dm_op`, `HYPERVISOR_memory_op`, event channels, and eventfd wait queues connect Linux userspace events to Xen device-model interrupt and virtio-mmio I/O notification paths.

## Risks
This is a high-privilege boundary: missing domid checks, user-copy validation, or lockdown handling can expose arbitrary hypercalls or foreign memory. Mapping code is sensitive to VMA size, wrapping, partial failure, per-frame error reporting, and double-free avoidance; VMA splitting is deliberately rejected. Eventfd paths have concurrency risks around wait-queue callbacks, SRCU cleanup, duplicate registrations, and guaranteeing no post-deassign interrupts. `dm_op` pins writable user pages and must always unpin dirty pages on all exits.

## Test and Build Signals
Build coverage depends on Xen, miscdevice, Xen memory interfaces, and optionally `CONFIG_XEN_PRIVCMD_EVENTFD` and `CONFIG_XEN_ACPI`. Runtime signals include successful `/dev/xen/privcmd` registration, restricted-domain enforcement in non-dom0, correct per-frame errors from mmap batch retries, clean unmap on VMA close, eventfd assign/deassign behavior, and no leaked unpopulated pages or lingering eventfd callbacks after device close/module exit.
