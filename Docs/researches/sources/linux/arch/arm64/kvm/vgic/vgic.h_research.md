# Research: sources/linux/arch/arm64/kvm/vgic/vgic.h

## Purpose
This header defines the VGIC-facing contract for ARM64 KVM: constants, addressing helpers, inline IRQ predicates, and the cross-file API surface used by the generic VGIC core and version-specific backends.

## Important APIs/Data Structures
It exposes affinity macros, address helpers, and inline predicates like `irq_is_pending()`, `vgic_irq_is_mapped_level()`, `vgic_irq_get_lr_count()`, `vgic_try_get_irq_ref()`, and `vgic_supports_direct_irqs()`. The file declares the central service APIs such as `vgic_get_irq()`, `vgic_queue_irq_unlock()`, `vgic_lazy_init()`, `vgic_init()`, v2/v3/v5 backend hooks, ITS hooks, and nested VGIC helpers.

## Control Flow
As a header, it does not own execution flow, but it partitions the VGIC stack. Generic code calls through these declarations into versioned implementations, while inline helpers normalize common decisions such as pending-state tests, MMIO overlap checks, and host capability checks before the runtime enters backend-specific paths.

## Dependencies
The file depends on `<linux/irqchip/arm-gic-common.h>` and `<asm/kvm_mmu.h>`, plus type definitions supplied by the wider KVM/VGIC subsystem. It is the local dependency root for `vgic.c` and any backend files that include shared VGIC declarations.

## Integration Points
[`sources/linux/arch/arm64/kvm/vgic/vgic.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/vgic/vgic.c) implements part of this interface. The rest of the declarations are intended for other VGIC backend and ITS files, letting KVM core code remain version-agnostic while still selecting v2, v3, or v5 behavior.

## Risks
Because this header centralizes prototypes and helper semantics, drift between declarations and implementations is a high risk. The large API surface also makes capability confusion possible, especially around direct IRQ support, nested virtualization, and private IRQ numbering in the GICv5 path.

## Test/Build Signals
The strongest signal is compile-time consistency: any signature mismatch across VGIC objects shows up at build or link time. Runtime validation depends on the same integration tests that exercise `vgic.c`, especially guest IRQ injection, MMIO registration, ITS/LPI support, and nested guest interrupt state handling.
