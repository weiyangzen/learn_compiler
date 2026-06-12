# Research: sources/linux/arch/loongarch/include/asm/kvm_eiointc.h

## Purpose
Defines the LoongArch-side contract for KVM extioi irqchip model. The file comment highlights copyright (c) 2024 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: EIOINTC_IRQS, EIOINTC_ROUTE_MAX_VCPUS, EIOINTC_IRQS_U64_NUMS, EIOINTC_IRQS_NODETYPE_COUNT, EIOINTC_BASE, EIOINTC_SIZE, EIOINTC_NODETYPE_START, EIOINTC_NODETYPE_END, EIOINTC_IPMAP_START, EIOINTC_IPMAP_END
- structs: loongarch_eiointc, kvm, kvm_io_device
- functions/hooks: DECLARE_BITMAP, kvm_loongarch_register_eiointc_device, eiointc_set_irq

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <kvm/iodev.h>

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
