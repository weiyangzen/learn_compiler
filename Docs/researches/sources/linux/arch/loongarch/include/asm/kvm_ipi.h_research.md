# Research: sources/linux/arch/loongarch/include/asm/kvm_ipi.h

## Purpose
Defines the LoongArch-side contract for KVM virtual IPI definitions. The file comment highlights copyright (c) 2024 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: LARCH_INT_IPI, IOCSR_IPI_BASE, IOCSR_IPI_SIZE, IOCSR_IPI_STATUS, IOCSR_IPI_EN, IOCSR_IPI_SET, IOCSR_IPI_CLEAR, IOCSR_IPI_BUF_20, IOCSR_IPI_BUF_28, IOCSR_IPI_BUF_30
- structs: loongarch_ipi, kvm, kvm_io_device, ipi_state
- functions/hooks: kvm_loongarch_register_ipi_device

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
