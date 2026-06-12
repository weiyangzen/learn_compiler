# Research: sources/linux/arch/loongarch/kvm/intc/dmsintc.c

## Purpose
This file emulates the LoongArch direct MSI interrupt controller (DMSINTC) for KVM guests. It receives MSI-style message writes, maps them to guest CPUs and vectors, and injects aggregated AVEC/message interrupts.

## Important APIs/Data Structures
Important functions are `dmsintc_inject_irq()`, `dmsintc_deliver_msi_to_vcpu()`, `dmsintc_set_irq()`, and the KVM device hooks `kvm_dmsintc_create()`, `kvm_dmsintc_destroy()`, and `kvm_dmsintc_set_attr()`. The core data structures are `struct loongarch_dmsintc` and each vCPU’s `struct dmsintc_state` with `vector_map[]`.

## Control Flow
MSI delivery starts in `dmsintc_set_irq()`, which decodes target CPU and vector from the MSI address, resolves a vCPU by CPUID, and forwards to `dmsintc_deliver_msi_to_vcpu()`. That function sets the vector bit in the destination vCPU state and kicks an `INT_AVEC` interrupt. On actual injection, `dmsintc_inject_irq()` atomically drains pending vector maps into guest ISR CSRs `ISR0..ISR3`.

## Dependencies
It depends on LoongArch KVM CSR helpers, vCPU lookup by CPUID, interrupt injection helpers from the generic vCPU ioctl path, and message-address field definitions from `<asm/kvm_dmsintc.h>`. It is conditionally useful only when the host/guest support message interrupts.

## Integration Points
`pch_pic.c` routes MSI traffic here when the MSI address lies in the configured DMSINTC range. `interrupt.c` recognizes `INT_AVEC` and calls `dmsintc_inject_irq()` while delivering interrupts to a running guest.

## Risks
Target CPU resolution is based on guest CPUID mapping, so broken CPUID setup in `vcpu.c` can misroute interrupts. The code assumes vector numbers are `<256`; anything outside that is rejected. The `vector[]` locals in `dmsintc_inject_irq()` are only written when atomic state is nonzero, so the function relies on the subsequent conditionals to avoid consuming uninitialized entries.

## Test/Build Signals
Build success depends on the DMSINTC device type and CSR helpers being present. Runtime validation includes successful MSI routing into guest ISR registers and correct behavior of the control attributes that set message-address base/size.
