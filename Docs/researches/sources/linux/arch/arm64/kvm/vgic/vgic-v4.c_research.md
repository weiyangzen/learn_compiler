# Research: sources/linux/arch/arm64/kvm/vgic/vgic-v4.c

## Purpose
This file bridges KVM’s virtual ITS/VGIC model with host GICv4/GICv4.1 direct interrupt injection. It manages vPE doorbells, VLPI/VSGI mapping state, residency transitions, and VFIO-driven forwarding of physical MSIs into guest LPIs.

## Important APIs/data structures
Important APIs include:
- Doorbell and residency: `vgic_v4_doorbell_handler()`, `vgic_v4_request_vpe_irq()`, `vgic_v4_load()`, `vgic_v4_put()`, `vgic_v4_commit()`
- vSGI support: `vgic_v4_configure_vsgis()`, `vgic_v4_enable_vsgis()`, `vgic_v4_disable_vsgis()`
- Setup/teardown: `vgic_v4_init()`, `vgic_v4_teardown()`
- Forwarding API: `kvm_vgic_v4_set_forwarding()`, `kvm_vgic_v4_unset_forwarding()`
- State query: `vgic_v4_get_vlpi_state()`

The main data structures are the per-vCPU `its_vpe` objects embedded under `vgic_v3` CPU state and the VM-wide `its_vm` array of vPE pointers.

## Control flow
There are two main flows.

Direct MSI forwarding:
1. VFIO or irq routing code calls `kvm_vgic_v4_set_forwarding()`.
2. The code resolves the guest ITS mapping for `(devid, eventid)` into a `vgic_irq`.
3. It emits `its_map_vlpi()`, marks the IRQ as hardware-backed, and transfers pending state into the host irqchip.
4. Removal uses `kvm_vgic_v4_unset_forwarding()`, which unmaps the VLPI and clears the hardware flag.

Scheduling/residency:
1. `vgic_v4_load()` pins a vPE to the current physical CPU redistributor and makes it resident before guest entry.
2. `vgic_v4_put()` makes the vPE non-resident on exit, optionally arming a doorbell if the vCPU is sleeping or nested.
3. Doorbell interrupts mark pending work and kick the target vCPU thread.

## Dependencies
This file depends on ITS mapping services provided by the irqchip layer (`its_alloc_vcpu_irqs()`, `its_map_vlpi()`, `its_make_vpe_resident()` and related helpers), core VGIC IRQ lookup helpers, and `vgic-its.c` translation logic for resolving MSIs.

## Integration points
`vgic-v3.c` calls the residency hooks during vCPU load/put. `vgic-mmio-v3.c` toggles direct SGI mode and uses `vgic_v4_configure_vsgis()`. `vgic-its.c` and external VFIO/irq-routing flows rely on the forwarding APIs to upgrade emulated LPIs into direct VLPIs.

## Risks
Residency and doorbell handling are race-prone because pending state can change while a vPE is transitioning non-resident. The file explicitly locks around GICv4.1 doorbell completion for that reason. Another risk is that guest ITS remapping and host-side forwarding callbacks are only loosely coupled; a guest DISCARD/MAPTI cycle without a fresh VFIO callback intentionally falls back to software injection.

## Test/build signals
Signals include successful vPE IRQ allocation, correct doorbell enable/disable behavior, and successful mapping/unmapping of forwarded VLPIs. Runtime correctness also depends on the host GICv4 driver accepting affinity and residency changes. There are no standalone tests in this file.
