# Research: sources/linux/include/linux/irqchip/arm-gic.h

## Purpose
This header defines ARM GICv1/v2 CPU-interface, distributor, and virtualization control register constants, plus public helper APIs for the classic ARM GIC driver.

## Important APIs and Data Structures
The header provides `GIC_CPU_*`, `GIC_DIST_*`, `GICH_*`, `GICC_*`, and VMCR/LR bitfield macros. It forward-declares `struct gic_chip_data` and APIs including `gic_cascade_irq()`, CPU interface down/save/restore, distributor save/restore, `gic_of_init()`, `gic_of_init_child()`, `gic_send_sgi()`, `gic_get_cpu_id()`, `gic_migrate_target()`, and `gic_get_sgir_physaddr()`.

## Control Flow
Driver setup maps CPU and distributor interfaces, initializes root or child GIC instances, configures cascaded IRQs, and uses save/restore helpers across suspend or CPU state changes. SGI helpers target CPUs through GIC-specific IDs.

## Dependencies
The non-assembly portion includes IRQ domain support and uses device tree nodes, devices, and MMIO register definitions.

## Integration Points
It integrates older ARM GIC controllers with generic IRQ domains, Device Tree probing, CPU hotplug/suspend, cascaded controllers, SGI/IPI paths, and virtualization support.

## Risks
GICv2 register semantics differ from GICv3; mixing constants across versions can break routing or virtualization state. CPU ID mapping must be correct for SGIs and migration.

## Test/Build Signals
Tests should cover root and child GIC initialization, cascaded IRQ delivery, SGI sending, suspend/resume save-restore, CPU interface shutdown, and target migration.
