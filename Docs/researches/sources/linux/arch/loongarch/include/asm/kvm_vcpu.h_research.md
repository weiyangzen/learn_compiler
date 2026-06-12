# Research: sources/linux/arch/loongarch/include/asm/kvm_vcpu.h

## Purpose
Defines the LoongArch-side contract for KVM vCPU execution helpers. The file comment highlights copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: CPU_SIP0, CPU_SIP1, CPU_PMU, CPU_TIMER, CPU_IPI, CPU_AVEC, CPU_IP0, CPU_IP1, CPU_IP2, CPU_IP3
- structs: kvm_vcpu
- typedefs/aliases: larch_inst, EINVAL
- functions/hooks: kvm_own_lsx, kvm_save_lsx, kvm_restore_lsx, kvm_own_lasx, kvm_save_lasx, kvm_restore_lasx, kvm_own_lbt, kvm_queue_irq, kvm_dequeue_irq, kvm_queue_exception

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <linux/kvm_host.h>, <asm/loongarch.h>
- configuration toggles referenced directly: CONFIG_CPU_HAS_LSX, CONFIG_CPU_HAS_LASX, CONFIG_CPU_HAS_LBT

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
