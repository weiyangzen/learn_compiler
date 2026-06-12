# Research: sources/linux/arch/mips/kvm/interrupt.h

## Purpose
This header defines the internal priority numbering for KVM/MIPS exceptions and interrupts, plus the small API surface used by the rest of the subsystem to deliver interrupts, test timer state, translate IRQ numbers, and optionally initialize Loongson IPI emulation.

## Important APIs/Data Structures
- Priority constants `MIPS_EXC_RESET` through `MIPS_EXC_MAX` define the queue order for guest exceptions.
- `C_TI` names the Cause.TI bit used by timer-related logic.
- `extern u32 *kvm_priority_to_irq` exposes the active priority-to-IRQ lookup table.
- `u32 kvm_irq_to_priority(u32 irq)` is the reverse mapper implemented in `mips.c`.
- `int kvm_mips_pending_timer(struct kvm_vcpu *vcpu)` and `void kvm_mips_deliver_interrupts(struct kvm_vcpu *vcpu, u32 cause)` declare the interrupt helpers from `interrupt.c`.
- `kvm_init_loongson_ipi()` is conditionally declared for Loongson64 builds.

## Control Flow
- As a header, it has no runtime flow; its main role is to standardize exception-priority ordering so all KVM/MIPS files use the same bit positions.
- The priority list embeds an ordering policy: timer and I/O interrupts are represented as synthetic exception priorities alongside reset/debug/machine-check classes.

## Dependencies
- Intended for use with `struct kvm_vcpu` and `struct kvm`, which are supplied by generic KVM headers included before this file.
- Loongson-specific declarations are guarded by `CONFIG_CPU_LOONGSON64`.

## Integration Points
- Included by core files like `emulate.c`, `interrupt.c`, `loongson_ipi.c`, and `mips.c`.
- The constants here drive bitmap indexing in `vcpu->arch.pending_exceptions` and map onto the IRQ tables initialized in `mips.c`.

## Risks
- Because the priority values are serialized into bit positions, changing them would be a subsystem-wide ABI break inside the implementation.
- `MIPS_EXC_MAX` is an explicit upper bound used by bitmap scans; adding new priorities without updating that bound would silently truncate delivery.
- The header mixes generic priorities with platform-specific IPI/I/O concepts, so portability depends on the callback layer and IRQ tables staying aligned.

## Test/Build Signals
- Build-time signal is straightforward: any file using pending-exception bitmaps or IRQ mapping depends on this header compiling cleanly.
- Runtime validation shows up indirectly through correct interrupt ordering and correct `kvm_irq_to_priority()` behavior.
