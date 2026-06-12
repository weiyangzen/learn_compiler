# Research: sources/linux/arch/loongarch/include/asm/kvm_types.h

## Purpose
Defines the LoongArch-side contract for LoongArch KVM type aliases. The file comment highlights copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- Dependencies are mostly implicit kernel compile-time context: LoongArch types, core mm/irq helpers, and the consumers that include this header.

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
