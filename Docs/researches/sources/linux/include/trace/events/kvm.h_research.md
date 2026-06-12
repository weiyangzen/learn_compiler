# Research: sources/linux/include/trace/events/kvm.h

## Purpose
`kvm.h` defines common KVM tracepoints for exits to userspace, IRQ injection/ack, MMIO, FPU load, async page faults, halt polling, dirty ring, memory attributes, and MMU notifier aging/unmap ranges.

## Important APIs/data structures
- `TRACE_SYSTEM` is `kvm`.
- Trace events: `kvm_userspace_exit`, `kvm_vcpu_wakeup`, `kvm_set_irq`, `kvm_ack_irq`, `kvm_mmio`, `kvm_fpu`, `kvm_async_pf_completed`, `kvm_halt_poll_ns`, `kvm_dirty_ring_push`, `kvm_dirty_ring_reset`, `kvm_dirty_ring_exit`, `kvm_vm_set_mem_attributes`, `kvm_unmap_hva_range`, `kvm_age_hva`, `kvm_test_age_hva`, `kvm_try_async_get_page`, `kvm_async_pf_repeated_fault`, `kvm_async_pf_not_present`, `kvm_async_pf_ready`
- Event classes/templates: `kvm_async_get_page_class`, `kvm_async_pf_nopresent_ready`
- Events capture VCPU ids, GSI/irqchip/pin/source ids, MMIO address/data, async PF tokens/gfn, halt-poll timings, dirty ring slots, attributes, HVA ranges, and booleans/results.

## Control flow
KVM core emits events around userspace exits, virtual interrupt routing, MMIO emulation, async PF state, halt polling updates, dirty-ring producer/reset/exit, and memory invalidation callbacks.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; event arguments are supplied by KVM core and architecture-independent helpers.

## Integration points
Common trace surface used by virtualization debugging tools across KVM architectures, complemented by arch-specific KVM trace headers.

## Risks
Some fields require guest/host context to interpret; request and address values can be high-volume and sensitive.

## Test/build signals
Build signal is KVM tracepoint compatibility; runtime signal is `events/kvm/*` while running virtual machines.
