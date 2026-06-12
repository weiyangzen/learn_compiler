# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptpf_main.c

## Purpose
This file is the PF driver’s top-level lifecycle manager. It probes the CPT PF PCI function, initializes AF/PF and VF/PF mailbox transport, manages VF mailbox/FLR/ME interrupts, exposes sysfs knobs, enables/disables SR-IOV, initializes engine and LF state, and performs final teardown.

## Important APIs/data structures
- Probe/remove/SR-IOV entry points: `otx2_cptpf_probe()`, `otx2_cptpf_remove()`, `otx2_cptpf_sriov_configure()`, `cptpf_sriov_enable()`, `cptpf_sriov_disable()`.
- VF interrupt control: `cptpf_enable_vfpf_mbox_intr()`, `cptpf_disable_vfpf_mbox_intr()`, `cptpf_enable_vf_flr_me_intrs()`, `cptpf_disable_vf_flr_me_intrs()`, `cptpf_register_vfpf_intr()`.
- Deferred VF reset handling: `cptpf_flr_wq_handler()`, `cptpf_flr_wq_init()`, `cptpf_flr_wq_destroy()`, `cptpf_vf_flr_intr()`, `cptpf_vf_me_intr()`.
- Mailbox initialization: `cptpf_vfpf_mbox_init()` and `cptpf_afpf_mbox_init()`.
- Device setup helpers: `cpt_is_pf_usable()`, `cptpf_get_rid()`, `cptpf_check_block_implemented()`, `cptpf_device_init()`.
- Sysfs controls: `kvf_limits` and `sso_pf_func_ovrd`.

## Control flow
- PF probe enables the PCI device, DMA, BARs, and MSI-X vectors; verifies AF readiness; initializes AF/PF mailbox transport and its IRQ; records HW capabilities; initializes device-wide LF state; allocates CN10K LMT support; initializes engine-group bookkeeping; creates sysfs and devlink hooks; then returns ready.
- SR-IOV enable initializes VF/PF mailbox transport, FLR workqueue, and VF interrupts; determines CPT revision; discovers engine capabilities through temporary engine groups plus `LOAD_FVC`; creates default engine groups; enables VFs in PCI; and pins the module.
- SR-IOV disable reverses that order by disabling SR-IOV first, then VF interrupts, FLR workqueue, mailbox transport, and module reference.
- FLR handling is split: IRQs queue per-VF work items, and the work item sends `MBOX_MSG_VF_FLR` to AF, then clears transaction-pending state and reenables that VF’s FLR interrupt if AF responds.

## Dependencies
- Uses `otx2_cpt_hw_types.h`, `otx2_cpt_common.h`, `otx2_cpt_devlink.h`, `otx2_cptpf_ucode.h`, `otx2_cptpf.h`, `cn10k_cpt.h`, and `rvu_reg.h`.
- Depends on shared mailbox helpers from `otx2_cpt_mbox_common.c`.
- Relies on PF mailbox workers in `otx2_cptpf_mbox.c` and engine-group logic in `otx2_cptpf_ucode.c`.

## Integration points
- The probe path seeds `cptpf->lfs` and optional `cptpf->cpt1_lfs` for later inline-IPsec ownership.
- Capability discovery and default engine-group creation are prerequisites for VF service and inline RX-IPsec provisioning.
- Sysfs `kvf_limits` directly influences how many LFs VFs request during VF bring-up.
- Devlink registration is treated as part of PF availability.

## Risks
- Probe defers if AF is not ready; partial bring-up order is sensitive because mailbox transport must exist before AF register access.
- SR-IOV enable does a large amount of work before calling `pci_enable_sriov()`, so error unwind must clean mailbox, workqueue, and interrupt state correctly.
- `kvf_limits` is mutable through sysfs and can constrain VF LF requests; invalid expectations between PF and VF can cause VF init failures.
- Dual-block (`has_cpt1`) systems add another LF ownership domain and another source of block-address mistakes.

## Test/build signals
- Build signal: the module registers a `pci_driver` for PF device IDs.
- Runtime signal: successful PF probe yields AF mailbox readiness, engine-group initialization, sysfs/devlink visibility, and optional VF enablement.
- Failure signals include deferred probe when AF is absent, IRQ registration errors, and logged failures during capability discovery or engine-group creation.
