# Research: sources/linux/arch/loongarch/kvm/irqfd.c

## Purpose
This file provides the LoongArch-specific IRQ routing callbacks used by generic KVM irqfd/userspace injection paths. It maps routed IRQs either to the emulated PCH PIC or to MSI delivery logic.

## Important APIs/Data Structures
Important functions are `kvm_set_msi()`, `kvm_set_routing_entry()`, `kvm_arch_set_irq_inatomic()`, and `kvm_arch_intc_initialized()`. The file works with `struct kvm_kernel_irq_routing_entry`, `struct kvm_irq_routing_entry`, and the irqchip pin data embedded in routing entries.

## Control Flow
Userspace routing entries are converted by `kvm_set_routing_entry()` into kernel callbacks: `KVM_IRQ_ROUTING_IRQCHIP` becomes `kvm_set_pic_irq`, and `KVM_IRQ_ROUTING_MSI` becomes `kvm_set_msi`. Runtime injection then invokes those callbacks directly or through the in-atomic variant when the generic core can avoid sleeping.

## Dependencies
The implementation depends on `pch_pic_set_irq()` and `pch_msi_set_irq()` from the PCH PIC backend plus generic KVM irq-routing infrastructure. It also traces through the generic `trace/events/kvm.h` include path, though this file does not emit custom tracepoints itself.

## Integration Points
This is the bridge between generic irqfd/userspace IRQ injection and the LoongArch in-kernel irqchip. `vm.c` consults `kvm_arch_irqchip_in_kernel()`, and this file uses that same concept through `kvm_arch_intc_initialized()`.

## Risks
`kvm_set_msi()` returns `-1` on deassert, which is acceptable for the routing contract here but easy to misread as a hard error. Any mismatch between routing-entry setup and PIC/MSI device availability causes IRQ injection failures that surface far away from this file.

## Test/Build Signals
The practical validation is successful `KVM_IRQ_ROUTING_IRQCHIP` and `KVM_IRQ_ROUTING_MSI` operation from userspace and irqfd. `kvm_arch_intc_initialized()` is a simple runtime signal used by generic KVM to decide whether irqfd support is ready.
