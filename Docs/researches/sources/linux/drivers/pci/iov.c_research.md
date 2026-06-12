# Research: sources/linux/drivers/pci/iov.c

## Purpose
This file implements PCI Express SR-IOV support: PF capability initialization, VF bus/device numbering, VF creation/removal, sysfs controls, VF BAR resource management, enable/disable flows, state restore, and public SR-IOV driver APIs.

## Important APIs and Data Structures
Important exported APIs include `pci_iov_virtfn_bus()`, `pci_iov_virtfn_devfn()`, `pci_iov_vf_id()`, `pci_iov_get_pf_drvdata()`, `pci_enable_sriov()`, `pci_disable_sriov()`, `pci_num_vf()`, `pci_vfs_assigned()`, `pci_sriov_set_totalvfs()`, `pci_sriov_get_totalvfs()`, `pci_sriov_configure_simple()`, `pci_iov_vf_bar_set_size()`, and `pci_iov_vf_bar_get_sizes()`. The central data structure is `struct pci_sriov` attached to a PF `struct pci_dev`.

## Control Flow
Initialization finds the SR-IOV extended capability, disables VFE if firmware left it enabled, configures ARI if appropriate, reads TotalVFs and page size, sizes VF BARs, stores capability metadata, and computes maximum VF bus consumption. Enabling validates requested VF count, checks VF BAR resources and bus range, enables VF BAR resources, handles dependency links, calls `pcibios_sriov_enable()`, writes NumVFs and SR-IOV control bits, waits for hardware, creates VF devices, emits a uevent, and records `num_VFs`. Disabling removes VF devices, clears control bits, calls `pcibios_sriov_disable()`, removes dependency links, and resets NumVFs.

## Dependencies
The file depends on PCIe SR-IOV capability registers, generic PCI bus/device creation, sysfs links and attributes, driver core locking, MSI-related optional attributes, resource management, resizable BAR helpers, architecture hooks `pcibios_sriov_enable/disable`, and global PCI rescan/remove locking.

## Integration Points
PF drivers call the public enable/disable/configure helpers directly or via the `sriov_numvfs` sysfs attribute. PCI core initialization and teardown call `pci_iov_init()`, `pci_iov_release()`, `pci_iov_remove()`, `pci_iov_update_resource()`, and `pci_restore_iov_state()`. VF devices gain `physfn` links and optional MSI-X count controls.

## Risks
Enabling SR-IOV touches resources, bus numbers, config space, sysfs, and device creation; failure unwinding must remove partial VFs and clear hardware state. VF BAR sizing multiplies per-VF size by total VFs and can exceed assigned resources. Changing VF MSI-X count is blocked when a VF driver is bound. Disabling while VFs are assigned is prevented only by higher-level helpers such as `pci_sriov_configure_simple()`, so PF drivers must be disciplined.

## Test and Build Signals
Runtime tests should cover PF discovery attributes, sysfs `sriov_numvfs` enable/disable, VF sysfs links, bus-number range validation, insufficient resource failures, VF BAR resize before enable, restore after reset/resume, and refusal to modify SR-IOV while VFs are assigned.
