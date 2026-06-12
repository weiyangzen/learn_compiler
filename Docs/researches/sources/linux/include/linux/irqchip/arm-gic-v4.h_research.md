# Research: sources/linux/include/linux/irqchip/arm-gic-v4.h

## Purpose
This header defines ARM GICv4 virtual interrupt state and APIs used by KVM and ITS code for direct virtual LPI and virtual SGI delivery.

## Important APIs and Data Structures
Core structures are `struct its_vm`, `struct its_vpe`, `struct its_vlpi_map`, and `struct its_cmd_info`. Command types include VLPI map/get/property update, VPE schedule/deschedule/commit/invalidate, and VSGI property update. APIs include VCPU IRQ allocation, VPE residency control, VLPI map/unmap/get/property update, `its_init_v4()`, and `gic_cpuif_has_vsgi()`.

## Control Flow
KVM embeds VM and VPE structures, allocates vCPU IRQs, maps physical interrupts to VLPIs, schedules VPEs onto redistributors, commits VPE state, and invalidates or updates properties as guest interrupt state changes.

## Dependencies
The header depends on IRQ domains, fwnodes, pages, atomics, raw spinlocks, and GICv4 ITS implementation support.

## Integration Points
It integrates the ARM ITS irqchip with KVM vCPU state, irq_set_vcpu_affinity-style VLPI mapping, and GICv4/GICv4.1 hardware virtualization features.

## Risks
Lock ordering is documented as `vmapp_lock -> vpe_lock -> vmovp_lock`; violating it risks deadlock. VPE residency and doorbell state must remain synchronized with guest scheduling.

## Test/Build Signals
Tests should cover VM/VPE allocation, VLPI map/unmap, property updates with invalidation, VPE schedule/deschedule, doorbell behavior, and vSGI capability handling.
