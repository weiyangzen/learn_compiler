# Research: sources/linux/drivers/irqchip/irq-gic-v4.c

## Purpose

This file exposes a small, hypervisor-facing GICv4/GICv4.1 interface on top of normal Linux IRQ operations. It lets KVM allocate per-vCPU vPE doorbell interrupts, map physical LPIs as guest VLPIs, schedule or deschedule vPEs, invalidate vPE state, and update VLPI or vSGI properties without exposing the full ITS internals to the hypervisor code.

## Important APIs and Data Structures

- `its_init_v4()` records the parent GIC domain plus vPE and optional vSGI domain operations supplied by the ITS driver.
- `its_alloc_vcpu_irqs()` and `its_free_vcpu_irqs()` allocate and release a VM-local hierarchical domain whose interrupts represent vPE doorbells.
- `its_make_vpe_resident()`, `its_make_vpe_non_resident()`, `its_commit_vpe()`, and `its_invall_vpe()` send vPE scheduling commands through `irq_set_vcpu_affinity()`.
- `its_map_vlpi()`, `its_get_vlpi()`, `its_unmap_vlpi()`, and `its_prop_update_vlpi()` use the LPI irqchip's `irq_set_vcpu_affinity()` hook to manipulate guest-visible VLPIs.
- `its_prop_update_vsgi()` updates GICv4.1 virtual SGI state.
- `struct its_vm`, `struct its_vpe`, `struct its_vlpi_map`, and `struct its_cmd_info` are supplied by `linux/irqchip/arm-gic-v4.h`.

## Control Flow

The ITS driver calls `its_init_v4()` after it has created vPE and optional vSGI domain operations. VM setup calls `its_alloc_vcpu_irqs()`, which creates a named fwnode, builds a hierarchy under the GIC domain, initializes each `its_vpe`, allocates one doorbell interrupt per vPE, and optionally allocates a per-vPE SGI domain when both GICv4.1 and CPU-interface vSGI support are available.

When a vCPU is about to run, `its_make_vpe_resident()` sends `SCHEDULE_VPE`. For GICv4.0 it disables the physical doorbell IRQ before entering the guest; for GICv4.1 it passes virtual group-enable state instead. When a vCPU blocks or leaves guest context, `its_make_vpe_non_resident()` sends `DESCHEDULE_VPE`; GICv4.1 can request doorbell generation directly, while GICv4.0 unwinds nested doorbell disables if a doorbell is required.

VLPI mapping is expressed as a vCPU-affinity operation on the physical LPI IRQ. `its_map_vlpi()` marks the host IRQ `IRQ_DISABLE_UNLAZY` before asking the ITS irqchip to map the interrupt into the guest; failure clears the status flag. Unmapping clears the flag and passes `NULL` to `irq_set_vcpu_affinity()`. Property updates package the desired command type and property byte into `struct its_cmd_info`.

## Dependencies

This file depends on generic IRQ domain hierarchy, `irq_set_vcpu_affinity()`, per-IRQ status flags, MSI/LPI irqchip implementations in `irq-gic-v3-its.c`, and ARM64 CPU feature reporting for `ID_AA64PFR0_EL1.GIC`. It is functionally tied to KVM's GICv4 abstractions even though it is kept hypervisor-agnostic at the source boundary.

## Integration Points

KVM consumes these APIs to allocate VM/vCPU interrupt handles and to transition vPEs around guest entry and exit. The actual command execution is delegated to irqchip callbacks implemented in the ITS file: vPE domain operations handle doorbells and schedule/deschedule, while LPI irqchip callbacks handle MAP/GET/UNMAP/PROP_UPDATE for VLPIs. GICv4.1 vSGI support adds a per-vPE SGI irq domain that KVM can use as normal IRQs.

## Risks

Several entry points require non-preemptible context and warn if called while preemptible. The file intentionally multiplexes multiple operations through `irq_set_vcpu_affinity()`, so command type validation and locking live in the lower ITS irqchip. GICv4.0 and GICv4.1 diverge in doorbell behavior; incorrect feature detection can leave doorbells enabled, disabled, or not generated. Error unwinding in `its_alloc_vcpu_irqs()` removes the main domain/fwnode but does not explicitly free already allocated per-vPE SGI domains on mid-loop failure.

## Test and Build Signals

Build signals include `CONFIG_ARM64` feature handling, availability of `arm-gic-v4.h`, and matching ITS vPE/vSGI domain operations. Runtime signals include the log `ITS: Enabling GICv4 support`, successful VM creation with one vPE IRQ per vCPU, guest MSI passthrough using VLPIs, correct doorbell interrupts when vCPUs block, and vSGI availability only when both GICv4.1 ITS support and CPU-interface support are present.
