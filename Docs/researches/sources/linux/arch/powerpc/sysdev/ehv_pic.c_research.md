# Research: sources/linux/arch/powerpc/sysdev/ehv_pic.c

## Purpose
Implements the interrupt controller backend for the ePAPR embedded hypervisor PIC, including Linux IRQ chip/domain mapping, EOI behavior, trigger-type translation, and SMP affinity updates.

## Important APIs/Data Structures
Key state includes `global_ehv_pic`, `ehv_pic_lock`, `hwirq_intspec[]`, and optional `mpic_percpu_base_vaddr` for direct MPIC EOI. Main entry points are `ehv_pic_get_irq()` and `ehv_pic_init()`. Two IRQ chips exist: the normal `ehv_pic_irq_chip` that EOIs through hypervisor calls, and `ehv_pic_direct_eoi_irq_chip` that writes directly to MPIC EOI.

## Control Flow
`ehv_pic_init()` finds the HV PIC node, allocates an `ehv_pic` object, creates a linear IRQ domain, optionally maps the per-CPU MPIC base for direct EOI, installs affinity support, detects core-interrupt mode from `has-external-proxy`, and sets the domain as default. Incoming interrupts are fetched by `ehv_pic_get_irq()`, which reads EPR in core-interrupt mode or calls `ev_int_iack()` otherwise, then maps the returned vector via the domain. Domain mapping chooses the IRQ chip based on the stored interrupt specifier and MPIC direct flag, sets `handle_fasteoi_irq`, and installs default trigger type. Trigger changes and affinity updates are serialized with `ehv_pic_lock` around hypervisor config access.

## Dependencies
Depends on ePAPR hypervisor interrupt calls (`ev_int_*`), OF discovery/mapping, Linux IRQ domain APIs, SMP CPU selection, and optional Freescale MPIC per-CPU EOI registers.

## Integration Points
Serves as the architecture interrupt controller for systems using the ePAPR HV PIC and becomes the default IRQ domain. Also cooperates with MPIC direct EOI on mixed setups.

## Risks
The translation from firmware sense encoding to Linux IRQ types and back to vector/priority bits is subtle; bad mappings cause mis-triggered interrupts. Global singleton state means this backend assumes one controller instance. Direct EOI support depends on the per-CPU MPIC mapping being valid.

## Test/Build Signals
Built under `CONFIG_PPC_EPAPR_HV_PIC`. Runtime signals include successful init without `epapr,hv-pic` errors, correct vector mapping, and working interrupt delivery/affinity changes. Missing OF nodes or failed `of_iomap()` calls are explicit failure signals.
