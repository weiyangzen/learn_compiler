# Research: sources/linux/arch/loongarch/include/asm/kvm_pch_pic.h

## Purpose
Defines the LoongArch-side contract for KVM PCH PIC model. The file comment highlights copyright (c) 2024 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: PCH_PIC_SIZE, PCH_PIC_INT_ID_START, PCH_PIC_INT_ID_END, PCH_PIC_MASK_START, PCH_PIC_MASK_END, PCH_PIC_HTMSI_EN_START, PCH_PIC_HTMSI_EN_END, PCH_PIC_EDGE_START, PCH_PIC_EDGE_END, PCH_PIC_CLEAR_START
- structs: loongarch_pch_pic, kvm, kvm_io_device, kvm_kernel_irq_routing_entry
- functions/hooks: kvm_loongarch_register_pch_pic_device, pch_pic_set_irq, pch_msi_set_irq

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
