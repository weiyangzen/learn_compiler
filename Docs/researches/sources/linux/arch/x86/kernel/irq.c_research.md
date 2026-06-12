# Research: sources/linux/arch/x86/kernel/irq.c

## Purpose
Holds the common x86 interrupt-dispatch and accounting code shared by 32-bit and 64-bit kernels. It exports per-CPU interrupt statistics, prints x86-specific interrupt classes to `/proc/interrupts`, dispatches normal external vectors to IRQ descriptors, and handles several architecture-specific system vectors including platform IPIs and KVM posted interrupts.

## Important APIs/Data Structures
- Per-CPU `irq_stat`, `__softirq_pending`, and `hardirq_stack_ptr` plus global `irq_err_count` expose the arch interrupt-accounting state.
- `arch_show_interrupts()`, `arch_irq_stat_cpu()`, and `arch_irq_stat()` summarize architecture-specific interrupt counters for procfs and `/proc/stat`.
- `common_interrupt` is the generic external-vector handler that looks up the current CPU's `vector_irq[]` mapping and dispatches the descriptor.
- `call_irq_handler()`, `reevaluate_vector()`, and `fixup_irqs()` implement vector lookup, race recovery, and hotplug/offline cleanup.
- System-vector handlers like `sysvec_x86_platform_ipi`, `sysvec_irq_work` consumers, `sysvec_kvm_posted_intr_*`, and `sysvec_posted_msi_notification` handle architecture-defined IPIs outside the generic IRQ layer.

## Control Flow
Normal device interrupts arrive via `common_interrupt`, which saves the old `irq_regs`, verifies RCU is watching, and asks `call_irq_handler()` to fetch the current CPU/vector mapping. If a descriptor is present it dispatches through either `generic_handle_irq_desc()` or the 32-bit stack-switch wrapper; otherwise it reevaluates the mapping under `vector_lock` to recover races against free/request transitions and falls back to `apic_eoi()` for truly unhandled vectors. Separate sysvec handlers acknowledge APIC EOIs, increment the appropriate per-CPU counters, and invoke platform- or KVM-specific callbacks. Posted MSI notification handling is the most involved path: it marks a handler-active flag, harvests pending PIR bits several times for coalescing, rearms notifications, processes any late arrivals once more, and only then EOIs and exits interrupt context.

## Dependencies
Depends on APIC/IO-APIC vectoring, generic IRQ descriptors and chips, KVM posted interrupt data structures, thermal and machine-check accounting, hotplug helpers, and procfs tracing macros for vector events.

## Integration Points
This is the core architecture dispatch layer between low-level IDT/sysvec entry code and the generic IRQ subsystem. `irqinit.c` and vector-management code populate the `vector_irq[]` mappings it consumes, while KVM and other arch subsystems hook their special vectors into the handlers defined here.

## Risks
Vector races during free/request and CPU hotplug are a major source of subtle bugs, which is why the file contains explicit reevaluation and retrigger logic. The posted-MSI path is also sensitive because it intentionally delays APIC EOI until PIR harvesting is complete to avoid losing wakeups or leaving stale ISR state.

## Test/Build Signals
Build signals are successful compilation of the many configuration-gated sysvec handlers. Runtime signals include correct `/proc/interrupts` accounting, no floods of `unexpected IRQ trap` or `No irq handler` messages, and stable delivery of platform/KVM special vectors.
