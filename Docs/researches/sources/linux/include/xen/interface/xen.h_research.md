# Research: sources/linux/include/xen/interface/xen.h

## Purpose
`interface/xen.h` is the core public Xen guest ABI header. It defines hypercall numbers, virtual IRQs, MMU update operations, domain ids, shared VCPU/domain structures, start-of-day boot information, console metadata, and miscellaneous public operation containers.

## Important APIs/data structures
- Hypercall numbers such as `__HYPERVISOR_memory_op`, `sched_op`, `event_channel_op`, `physdev_op`, `vcpu_op`, and `xen_version`.
- `struct mmu_update`, `struct mmuext_op`, and `MMU_*`/`MMUEXT_*` constants define PV MMU update protocols.
- `struct vcpu_time_info`, `vcpu_info`, and `shared_info` are shared-memory contracts with Xen.
- `struct start_info` is the PV guest boot contract.
- `domid_t`, `DOMID_*`, `struct multicall_entry`, `dom0_vga_console_info`, and `tmem_op` are common ABI building blocks.

## Control flow
At boot Xen provides `start_info`, including shared-info location, XenStore and console references, page tables, memory lists, module/initrd data, and command line. During runtime the guest issues hypercalls by number, shares event and time state through `shared_info`, updates PV page tables with MMU hypercalls, and receives virtual interrupts through event channels.

## Dependencies
The header includes `asm/xen/interface.h` for architecture-specific types and limits, and references architecture structs such as `arch_vcpu_info`, `arch_shared_info`, and PV clock types.

## Integration points
Nearly all Linux Xen support depends on this file: boot, timekeeping, event channels, memory management, suspend/resume, console, XenBus setup, and privileged domain interactions.

## Risks
This is highly ABI-sensitive. MFN/PFN confusion, incorrect page-table pinning/order, or torn `vcpu_time_info` reads can cause severe boot or runtime failures. Shared event-channel masking requires careful pending-bit handling to avoid lost wakeups.

## Test/build signals
Build coverage is broad across Xen-enabled architectures. Runtime signals include successful PV boot from `start_info`, stable clock reads, delivered event upcalls, working hypercalls, and valid shared-info mappings.
