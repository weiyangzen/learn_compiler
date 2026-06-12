# Research: sources/linux/drivers/hv/mshv_irq.c

## Purpose
This file manages the guest IRQ routing table for MSHV partitions. It accepts userspace MSI routing entries, converts them into an internal per-GSI table, swaps the table under RCU, and provides helpers to translate a GSI into Hyper-V virtual interrupt parameters.

## Important APIs/Data Structures
- `mshv_update_routing_table()` builds and installs a new `struct mshv_girq_routing_table`.
- `mshv_free_routing_table()` frees the table during partition teardown.
- `mshv_ret_girq_entry()` returns a stable routing entry under SRCU or the IRQ lock.
- `mshv_copy_girq_info()` converts `struct mshv_guest_irq_ent` fields into `struct mshv_lapic_irq`.
- `MSHV_MAX_GUEST_IRQS` and `struct mshv_guest_irq_ent` are declared in `mshv_root.h`.

## Control Flow
Routing updates validate user entries, reject GSIs above the maximum and nonzero `address_hi`, size a flexible table to the highest GSI, and enforce a one-to-one GSI-to-MSI mapping. Under `partition->pt_irq_lock`, the new table replaces the old RCU pointer and `mshv_irqfd_routing_update()` refreshes active irqfd cached interrupt information. The old table is freed only after an expedited SRCU grace period.

Lookup returns an all-zero entry with `guest_irq_num` set when no valid routing table exists or the GSI is out of range, allowing premature irqfd registration to remain inactive until routing is later installed. Copying decodes vector, APIC ID, interrupt type, and architecture-specific level/logical/asserted bits.

## Dependencies
The file depends on Linux kernel allocation and module headers, `asm/mshyperv.h`, local eventfd routing update APIs, and MSHV root partition structures.

## Integration Points
`mshv_root_main.c` dispatches `MSHV_SET_MSI_ROUTING` ioctls to `mshv_update_routing_table()` and frees the table during partition destruction. `mshv_eventfd.c` calls `mshv_ret_girq_entry()` and `mshv_copy_girq_info()` to maintain cached interrupt data for irqfds.

## Risks
Routing is concurrency-sensitive: irqfd callbacks can read routing while userspace replaces it. The RCU pointer, partition IRQ mutex, SRCU synchronization, and irqfd seqcount must stay aligned. The MSI decoding is architecture-specific and currently rejects high MSI address bits.

## Test/Build Signals
Build conditionals cover x86 and arm64 interrupt-control fields. Runtime signals include correct rejection of duplicate GSIs, successful routing replacement with active irqfds, interrupt injection using the new vector/APIC ID after update, and no use-after-free during concurrent irqfd wakeups.
