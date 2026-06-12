# Research: sources/linux/arch/powerpc/kvm/mpic.c

## Purpose
Implements an in-kernel emulation of the Freescale MPIC/OpenPIC interrupt controller for PowerPC KVM guests, including MMIO register emulation, interrupt routing, CPU attachment, MSI handling, and KVM device attributes.

## Important APIs/Data Structures
The central model is `struct openpic`, which contains controller-wide config, source registers, destination CPU state, timers, MSI banks, MMIO-region descriptors, and locking. Supporting structures include `irq_source`, `irq_dest`, `irq_queue`, and `mem_reg`. Public integration points are `kvm_mpic_ops`, `kvmppc_mpic_connect_vcpu()`, `kvmppc_mpic_disconnect_vcpu()`, `kvmppc_mpic_set_epr()`, `kvm_set_msi()`, and `kvm_set_routing_entry()`.

## Control Flow
MMIO accesses enter through `kvm_mpic_read()/write()`, which dispatch by region to global, timer, source, CPU, MSI, or summary handlers. Register writes update controller state and eventually call `openpic_update_irq()` to recompute per-source activity and fan interrupts out through `IRQ_local_pipe()`. Per-CPU acknowledgement and completion are modeled by `openpic_iack()` and CPU EOI handling, which move interrupts between raised and servicing queues and notify KVM when an IRQ is acked. Device creation configures model-specific features (`MPIC_20` vs `MPIC_42`), sets default routing, resets controller state, and publishes the controller into `kvm->arch.mpic`.

## Dependencies
Depends on generic KVM device and I/O bus infrastructure, `asm/mpic.h`, `asm/kvm_ppc.h`, and KVM IRQ routing helpers. It uses KVM vCPU interrupt enqueue/dequeue functions to raise or lower guest external interrupt lines.

## Integration Points
Userspace sees this as a `struct kvm_device_ops` implementation with attribute groups for base address, register access, and source activity. VCPUs attach through `KVM_CAP_IRQ_MPIC`, after which `powerpc.c` routes guest interrupt ioctl/capability operations into this device. MSI and irqchip routing entries also terminate here.

## Risks
This is a large hand-rolled device model with many register semantics, and subtle queueing mistakes can break interrupt ordering, masking, or EOI behavior. Some paths are deliberately incomplete or simplified, such as summary registers and non-INT outputs. The model also relies on a single global lock around state changes, which is simple but can hide latent ordering assumptions and performance bottlenecks.

## Test/Build Signals
The file exposes a full KVM device implementation and multiple public routing helpers, which is the main build signal. Good validation targets are MMIO register dumps, directed vs distributed delivery, IPIs, timer interrupts, MSI clear-on-read behavior, CPU connect/disconnect, and KVM attribute get/set coverage.
