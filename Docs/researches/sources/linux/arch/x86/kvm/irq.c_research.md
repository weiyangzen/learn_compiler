# Research: sources/linux/arch/x86/kvm/irq.c

## Purpose
This file is the x86 KVM IRQ orchestration layer that sits above concrete interrupt controllers. It decides whether interrupts exist or are injectable, routes MSI/PIC/IOAPIC/Hyper-V/Xen events, manages irqfd fast paths and posted-interrupt bypass integration, and exposes default irqchip save/restore and routing helpers.

## Important APIs/data structures
- Interrupt query/injection helpers include `kvm_cpu_has_pending_timer()`, `kvm_cpu_has_extint()`, `kvm_cpu_has_injectable_intr()`, `kvm_cpu_has_interrupt()`, `kvm_cpu_get_extint()`, `kvm_cpu_get_interrupt()`, and `kvm_inject_pending_timer_irqs()`.
- Routing helpers include `kvm_set_msi()`, `kvm_arch_set_irq_inatomic()`, `kvm_set_routing_entry()`, `kvm_arch_irq_routing_update()`, and default routing construction.
- IOAPIC/LAPIC coordination helpers are `kvm_scan_ioapic_irq()` and `kvm_scan_ioapic_routes()`.
- irqfd/posted-interrupt logic is handled by `kvm_pi_update_irte()`, `kvm_arch_irq_bypass_add_producer()`, `kvm_arch_irq_bypass_del_producer()`, and `kvm_arch_update_irqfd_routing()`.
- Userspace APIs include `kvm_vm_ioctl_irq_line()`, `kvm_vm_ioctl_get_irqchip()`, and `kvm_vm_ioctl_set_irqchip()`.

## Control flow
- vCPU execution asks this layer whether a timer, external interrupt, or LAPIC interrupt is pending; the answer depends on LAPIC mode, PIC presence, Xen state, guest mode, and APICv state.
- `kvm_cpu_get_interrupt()` first consumes non-APIC external sources, then falls back to LAPIC interrupt selection and acknowledgement.
- Routing setup converts userspace `kvm_irq_routing_entry` objects into internal handlers and per-type metadata; later `kvm_set_irq()` calls fan into those handlers.
- MSI routing builds a `struct kvm_lapic_irq` from MSI message fields and delivers it through LAPIC helpers, optionally via a fast in-atomic path.
- IOAPIC scan helpers mark which vectors require EOI interception because of level-triggered routes or stale pending EOIs.
- irqfd bypass code tracks whether device interrupts can be posted directly to a single vCPU and updates IRTE state accordingly.

## Dependencies
- Depends on LAPIC/APICv helpers, PIC and IOAPIC emulation, Hyper-V routing, Xen event-channel support, irqfd/IRQ-bypass core, and x86 vendor hooks such as `pi_update_irte()`.
- Uses tracepoints, SRCU routing-table access, and core KVM request helpers.

## Integration points
- Concrete backends are `i8259.c`, `ioapic.c`, `hyperv.c`, and Xen support code.
- Userspace IRQ line injection and irqchip save/restore call through this file.
- Posted interrupt support ties into IOMMU/irqfd producer registration and host-side interrupt remapping.
- Default GSI routing for legacy PIC+IOAPIC setups is constructed here.

## Risks
- This file centralizes policy decisions spanning split IRQ chip, full in-kernel IRQ chip, APICv, guest mode, and vendor-specific acceleration; subtle mode mismatches can cause lost or duplicate interrupts.
- The fallback behavior for stale IOAPIC EOIs and fast MSI delivery is performance-sensitive and correctness-sensitive.
- Posted-interrupt bypass requires accurate single-vCPU destination analysis; mistakes can misroute host device interrupts.
- Hyper-V and Xen special cases broaden the matrix of valid routing types and feature checks.

## Test/build signals
- Several functions are exported with `EXPORT_SYMBOL_FOR_KVM_INTERNAL`, signaling reuse across x86 KVM internals.
- Tracepoints such as `trace_kvm_msi_set_irq()` and `trace_kvm_pi_irte_update()` instrument important routing transitions.
- `WARN_ON_ONCE()` checks guard invalid irqchip mode assumptions and bypass state mismatches.
- `#ifdef CONFIG_KVM_IOAPIC`, `CONFIG_KVM_HYPERV`, and `CONFIG_KVM_XEN` clearly mark feature-dependent code paths.
