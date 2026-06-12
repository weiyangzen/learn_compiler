# Research: sources/linux/arch/powerpc/kernel/eeh_sysfs.c

## Purpose
Exposes per-device EEH state and controls via sysfs, including PE status visibility, thaw support for isolated PEs, and optional SR-IOV resume notification hooks on pSeries.

## Important APIs/data structures
- Generated readonly attributes `eeh_mode` and `eeh_pe_config_addr`.
- Read/write `eeh_pe_state` attribute that shows firmware and cached PE state and can clear isolation by calling `eeh_unfreeze_pe()`.
- Optional `eeh_notify_resume` attribute under `CONFIG_PCI_IOV && CONFIG_PPC_PSERIES`.
- Device lifecycle helpers `eeh_sysfs_add_device()` and `eeh_sysfs_remove_device()`.

## Control flow
- `eeh_sysfs_add_device()` exits if EEH is disabled or sysfs was already added, then creates the standard files and marks `EEH_DEV_SYSFS`.
- `eeh_pe_state_show()` queries platform `eeh_ops->get_state()` and prints both platform and cached state words.
- `eeh_pe_state_store()` only acts on isolated PEs, thawing them and clearing `EEH_PE_ISOLATED`.
- Optional SR-IOV support creates or removes `eeh_notify_resume` only for open-SR-IOV PFs described by device tree.

## Dependencies
- Depends on PCI/OF APIs, `pci_dev_to_eeh_dev()`, platform `eeh_ops`, and EEH core helpers like `eeh_unfreeze_pe()` and `eeh_pe_state_clear()`.

## Integration points
- Called from EEH device probe/removal flows in `eeh.c`.
- Provides user-space visibility and limited manual intervention paths for EEH-managed devices.

## Risks
- Manual thaw through sysfs can interfere with normal async recovery if used at the wrong time.
- The code must tolerate partially torn-down devices; `pdev->dev.kobj.sd` checks are used to avoid removing files from vanished parents.

## Test/build signals
- Build signal varies with SR-IOV/pSeries config options.
- Runtime signals include sysfs files appearing on EEH-enabled devices, readable state values, and successful thaw of isolated PEs when manually triggered.
