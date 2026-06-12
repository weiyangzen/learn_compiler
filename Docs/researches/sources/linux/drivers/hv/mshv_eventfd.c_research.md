# Research: sources/linux/drivers/hv/mshv_eventfd.c

## Purpose
This file implements MSHV irqfd and ioeventfd support, modeled after KVM. irqfd lets userspace signal an eventfd to inject a guest interrupt. ioeventfd lets guest MMIO doorbell writes signal an eventfd in userspace.

## Important APIs/Data Structures
- `irqfd_cleanup_wq` runs deferred irqfd teardown after wait-queue detachment.
- IRQ ack notifier APIs maintain `partition->irq_ack_notifier_list` and drive resamplefd signaling.
- `mshv_irqfd` instances track eventfd context, routing table entry, converted LAPIC interrupt, wait-queue entry, shutdown work, and optional resampler.
- `mshv_ioeventfd` instances track MMIO address/length, eventfd, datamatch/wildcard behavior, and Hyper-V doorbell ID.
- Public entry points are `mshv_set_unset_irqfd()`, `mshv_set_unset_ioeventfd()`, `mshv_eventfd_init/release()`, and irqfd workqueue init/cleanup.

## Control Flow
irqfd assignment obtains the eventfd, optionally creates or reuses a resampler for level-triggered interrupts, installs a custom wait-queue callback through `vfs_poll()`, updates routing under `pt_irqfds_lock`, and checks for already-pending events. Wakeups consume the eventfd counter, read a stable routing snapshot, try fast injection through the root-scheduler VP register page on x86_64, and fall back to `hv_call_assert_virtual_interrupt()`. Deassignment removes the active hlist node and flushes cleanup work.

ioeventfd assignment validates flags and natural sizes, creates a doorbell port through `mshv_register_doorbell()`, stores the resulting ID, and adds the entry under the partition mutex. Doorbell ISR callbacks find the matching ioeventfd under RCU and signal userspace. Deassignment unregisters the doorbell and releases the eventfd.

## Dependencies
The file depends on Linux eventfd, poll, waitqueue, workqueue, file-descriptor, hlist, spinlock, mutex, RCU/SRCU primitives, architecture APIC definitions on x86_64, Hyper-V hypercall helpers, and local routing/partition structures.

## Integration Points
`mshv_root_main.c` initializes per-partition lists, dispatches `MSHV_IRQFD` and `MSHV_IOEVENTFD` ioctls here, and releases eventfd state before partition destruction. `mshv_irq.c` feeds routing updates through `mshv_irqfd_routing_update()`. `mshv_synic.c` invokes `mshv_notify_acked_gsi()` for APIC EOI messages and delivers doorbell callbacks registered by ioeventfd.

## Risks
The race-sensitive irqfd shutdown ordering is critical: wait-queue detachment, hlist deactivation, RCU/SRCU synchronization, and workqueue flushing prevent use-after-free and post-deassign interrupts. Fast interrupt injection assumes root scheduler, x86_64 vector-page support, direct APIC ID mapping to `pt_vp_array`, and valid register pages. ioeventfd collision detection and doorbell cleanup must stay partition-mutex protected.

## Test/Build Signals
Build paths vary by `CONFIG_X86_64`, `CONFIG_X86`, and `CONFIG_ARM64`. Runtime signals include successful irqfd assignment/deassignment, resamplefd notification after EOI, tracepoints for ioeventfd assign/deassign, no interrupts after deassign returns, and no stale doorbell callbacks after partition release.
