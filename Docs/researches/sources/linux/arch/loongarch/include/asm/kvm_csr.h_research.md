# Research: sources/linux/arch/loongarch/include/asm/kvm_csr.h

## Purpose
Defines the LoongArch-side contract for KVM virtual CSR definitions. The file comment highlights copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: gcsr_read, gcsr_write, gcsr_xchg, read_gcsr_crmd, write_gcsr_crmd, read_gcsr_prmd, write_gcsr_prmd, read_gcsr_euen, write_gcsr_euen, read_gcsr_misc
- functions/hooks: kvm_read_sw_gcsr, kvm_write_sw_gcsr, kvm_set_sw_gcsr, kvm_change_sw_gcsr, __BUILD_CSR_OP

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <linux/uaccess.h>, <linux/kvm_host.h>, <asm/loongarch.h>, <asm/kvm_vcpu.h>

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
