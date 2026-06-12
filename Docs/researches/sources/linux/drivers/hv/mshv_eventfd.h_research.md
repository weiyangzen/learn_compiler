# Research: sources/linux/drivers/hv/mshv_eventfd.h

## Purpose
This header declares MSHV eventfd support shared between the root device, interrupt routing, and SynIC interrupt paths. It defines the in-kernel irqfd, irqfd resampler, and ioeventfd objects plus the public eventfd lifecycle and ioctl helper APIs.

## Important APIs/Data Structures
- `struct mshv_irqfd_resampler` groups irqfds sharing one GSI and owns an IRQ ack notifier.
- `struct mshv_irqfd` stores the partition pointer, eventfd context, cached guest IRQ routing entry, seqcount for routing snapshots, IRQ number, translated LAPIC IRQ, active hlist node, poll/waitqueue state, shutdown work, and optional resamplefd linkage.
- `struct mshv_ioeventfd` stores a doorbell-backed MMIO trigger and userspace eventfd notification state.
- Declared APIs cover partition init/release, IRQ ack notifier registration, GSI ack notification, irqfd assign/deassign, irqfd workqueue lifecycle, and ioeventfd assign/deassign.

## Control Flow
This header does not implement flow directly. Its structures are initialized in `mshv_eventfd_init()`, populated by `mshv_set_unset_irqfd()` and `mshv_set_unset_ioeventfd()`, used from SynIC interrupt context for EOI and doorbell delivery, and released from `mshv_eventfd_release()` during partition fd teardown.

## Dependencies
It depends on `linux/poll.h` for `poll_table`, the common MSHV hypercall declarations in `mshv.h`, and root partition/IRQ data structures in `mshv_root.h`.

## Integration Points
`mshv_root_main.c` includes this header for partition eventfd initialization, ioctl handling, workqueue module lifecycle, and release cleanup. `mshv_irq.c` calls `mshv_irqfd_routing_update()` after routing table replacement. `mshv_synic.c` calls `mshv_notify_acked_gsi()` and invokes doorbell callbacks registered through ioeventfd.

## Risks
These structs participate in wait-queue callbacks and RCU/SRCU-protected lists, so ownership and lifetime rules must match `mshv_eventfd.c`. The header exposes internal fields to multiple files; accidental direct manipulation outside the intended locking scheme would be risky.

## Test/Build Signals
Build success validates that eventfd users agree on field names and type dependencies. Runtime signals include successful ioctl-driven irqfd/ioeventfd setup, proper cleanup through partition release, and no stale references observed by SynIC interrupt handlers.
