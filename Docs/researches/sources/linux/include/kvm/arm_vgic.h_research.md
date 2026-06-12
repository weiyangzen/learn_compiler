# Research: sources/linux/include/kvm/arm_vgic.h

## Purpose
This header defines the virtual ARM Generic Interrupt Controller model used by KVM, including GICv2/v3/v4/v5 state, interrupt classification, ITS/LPI structures, and the main VGIC lifecycle and injection APIs.

## Important APIs/Data Structures
Important constants cover SGI/PPI/SPI/LPI limits, GICv5 INTID construction, and max CPU/LR counts. Core structures include `struct vgic_global`, `struct irq_ops`, `struct vgic_irq`, `struct vgic_io_device`, `struct vgic_its`, `struct vgic_redist_region`, `struct vgic_dist`, GICv2/v3/v5 CPU interfaces, and `struct vgic_cpu`.

## Control Flow
VM creation initializes distributor state and selects a VGIC model. vCPU init allocates private IRQ and CPU-interface state. Runtime paths inject IRQs, queue active/pending interrupts, map/unmap physical IRQs, load/flush/sync hardware state around vCPU execution, and dispatch SGIs. ITS state maps device/event IDs into LPIs and caches translations.

## Dependencies
It depends on KVM core types, generic KVM I/O devices, xarrays, raw spinlocks, mutexes, static keys, GICv4/v5 irqchip definitions, list handling, and Linux IRQ core integration.

## Integration Points
VGIC is central to ARM KVM: timers and PMU inject PPIs, userspace configures irqchip devices and migration state, MMIO register emulation uses `kvm_io_device`, and physical interrupt forwarding uses GICv4/v5 paths.

## Risks
Interrupt ID classification differs for GICv5 encoded IDs versus legacy numeric INTIDs. Locking around `vgic_irq`, AP lists, ITS command queues, and LPI xarrays is critical. Migration ABI revisions and model-specific redistributor/distributor fields are compatibility-sensitive.

## Test/Build Signals
Signals include KVM selftests for irqchip creation, IRQ injection, MSI/ITS, migration restore, GICv2/v3/v5 model selection, physical IRQ mapping, and nested VGIC state.
