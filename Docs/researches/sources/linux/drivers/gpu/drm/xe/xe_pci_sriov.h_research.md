# Research: sources/linux/drivers/gpu/drm/xe/xe_pci_sriov.h

## Purpose
`xe_pci_sriov.h` declares the SR-IOV PCI callback and VF lookup helper, with stubs when PCI IOV support is not built.

## Important APIs/Data Structures
- `xe_pci_sriov_configure(struct pci_dev *pdev, int num_vfs)` enables or disables VFs.
- `xe_pci_sriov_get_vf_pdev(struct pci_dev *pdev, unsigned int vfid)` returns a referenced VF PCI device when `CONFIG_PCI_IOV` is enabled.
- The non-IOV stub for configure returns `0`.

## Control Flow
The header selects either real declarations or a compile-time inline stub based on `CONFIG_PCI_IOV`.

## Dependencies
Only `struct pci_dev` is forward-declared. The implementation depends on PCI IOV and Xe SR-IOV internals.

## Integration Points
- `xe_pci.c` installs `xe_pci_sriov_configure` in the `pci_driver`.
- PF management code uses the VF lookup helper for device links and VF identification.

## Risks
- In non-IOV builds, the configure stub returns success without enabling anything; callers should rely on the PCI core/configuration to avoid exposing unusable SR-IOV controls.
- The VF lookup helper is unavailable in the non-IOV branch, so users must be guarded by `CONFIG_PCI_IOV`.

## Test/Build Signals
- Build matrix with and without `CONFIG_PCI_IOV` validates both branches.
- Runtime validation is PCI SR-IOV sysfs behavior on PF-capable hardware.
