# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_sriov.c

## Purpose
This file manages SR-IOV mode transitions for the Nitrox PF driver. It validates VF counts, maps VF configurations to hardware queue topology, tears down PF crypto service when VFs are enabled, and restores PF functionality when SR-IOV is disabled.

## Important APIs/Data Structures
- Validation and mapping helpers: `num_vfs_valid`, `num_vfs_to_mode`, `vf_mode_to_nr_queues`.
- PF mode transitions: `nitrox_pf_cleanup`, `nitrox_pf_reinit`.
- SR-IOV lifecycle: `nitrox_sriov_init`, `nitrox_sriov_cleanup`, `nitrox_sriov_enable`, `nitrox_sriov_disable`.
- External control hook: `nitrox_sriov_configure(struct pci_dev *pdev, int num_vfs)`.

## Control Flow
`nitrox_sriov_configure` dispatches to enable or disable based on `num_vfs`. Enabling first validates that the requested VF count is one of 16, 32, 64, or 128, then calls `pci_enable_sriov`. On success it computes the VF mode, stores VF counts and per-VF queue width in `ndev->iov`, sets the SR-IOV flag, tears down PF crypto/service resources through `nitrox_pf_cleanup`, initializes SR-IOV-specific interrupts and mailbox handling, and programs the hardware VF configuration mode.

If SR-IOV initialization fails after PCI SR-IOV is enabled, the code disables SR-IOV again, clears PF state back to standalone mode, and attempts `nitrox_pf_reinit`.

Disabling checks whether SR-IOV is active and whether any VFs are still assigned to guests. If safe, it disables PCI SR-IOV, clears VF bookkeeping, tears down SR-IOV interrupt/mailbox resources, reprograms hardware back to PF mode, and reinitializes PF crypto queues and registration.

## Dependencies
- Linux PCI SR-IOV helpers and delay support.
- Nitrox device/common/HAL/ISR/mailbox layers from `nitrox_dev.h`, `nitrox_hal.h`, `nitrox_common.h`, `nitrox_isr.h`, and `nitrox_mbx.h`.

## Integration Points
- Hooked into the main PCI driver through `.sriov_configure`.
- Uses the same crypto registration and software-resource helpers as normal PF startup.
- Depends on mailbox support to communicate PF-assigned mode/queue information to VFs.

## Risks
- Enabling SR-IOV deliberately makes the PF not-ready and unregisters crypto algorithms, so callers must tolerate the PF becoming unavailable while VFs exist.
- Failure recovery after partial enable relies on `nitrox_pf_reinit`; if that reinit fails, the PF can remain degraded even after rollback.
- VF disable is blocked if VFs are attached to VMs, so user attempts to retract SR-IOV can fail with `-EPERM`.

## Test/Build Signals
- Build signal: this file is only meaningful in kernels with PCI SR-IOV enabled.
- Runtime signals: logs for invalid VF counts, SR-IOV enable success, and refusal to disable while VFs are assigned.
- Validation targets include each supported VF count, mailbox bring-up after enable, and PF crypto recovery after disable.
