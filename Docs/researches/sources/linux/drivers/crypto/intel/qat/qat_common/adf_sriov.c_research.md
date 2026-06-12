# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_sriov.c

## Purpose
Owns PF-side SR-IOV enable/disable policy, VF bookkeeping, PF2VF response workqueue management, and PF restart coordination around VF lifecycles.

## Important APIs/Data Structures
Exports `adf_schedule_vf2pf_handler`, `adf_disable_sriov`, `adf_sriov_configure`, `adf_reenable_sriov`, and PF workqueue init/exit helpers.

## Control Flow
A workqueue drains VF2PF requests asynchronously under migration locks and re-enables interrupts when processing completes. Enabling SR-IOV may tear down a running PF, add a minimal kernel config, allocate `vf_info` state, bring the PF back up, initialize VF mutexes/rate limits, configure IOV thread mapping, enable VF interrupts, and finally call `pci_enable_sriov`. Disabling SR-IOV refuses busy/resetting devices, notifies VFs of restart, waits for completion, disables SR-IOV and VF interrupts, clears thread mappings, destroys VF locks, and optionally restarts the PF without SR-IOV.

## Dependencies
Depends on PCI SR-IOV APIs, PF/VF message handlers, config store helpers, PF/VF interrupt controls from `adf_isr.c`, and device lifecycle helpers from `adf_init.c`.

## Integration Points
Invoked by the PCI SR-IOV configure callback and by device restart paths that need to re-enable prior VF configuration.

## Risks
This file coordinates device-wide teardown with live VF traffic. Ordering errors can strand VF state, leak interrupts, or restart the PF while VFs still expect service.

## Test/Build Signals
Successful `pci_enable_sriov`/`pci_disable_sriov`, correct VF request handling, and preserved PF restart behavior are the key signals.
