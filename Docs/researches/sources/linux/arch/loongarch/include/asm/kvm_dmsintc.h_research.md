# Research: sources/linux/arch/loongarch/include/asm/kvm_dmsintc.h

## Purpose
Defines the LoongArch-side contract for KVM dmsintc irqchip model. The file comment highlights copyright (c) 2025 loongson technology corporation limited.

## Important APIs/Data Structures
- structs: loongarch_dmsintc, kvm, dmsintc_state
- functions/hooks: kvm_loongarch_register_dmsintc_device, dmsintc_inject_irq, dmsintc_set_irq, dmsintc_deliver_msi_to_vcpu

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <linux/kvm_types.h>

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
