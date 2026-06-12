# Research: sources/linux/drivers/scsi/fnic/fnic_pci_subsys_devid.c

## Purpose

`fnic_pci_subsys_devid.c` maps Cisco VIC PCI subsystem device IDs to user-facing adapter family/model descriptions used by fnic probe and FDMI model reporting.

## Important APIs/Data Structures

- `fnic_pcie_device_table[]` is a static table of `{device, desc, subsystem_device, subsys_desc}` entries for Sereno, Cruz, Bodega, and Beverly device families and their VIC model strings.
- `fnic_get_desc_by_devid(struct pci_dev *pdev, char **desc, char **subsys_desc)` validates the PCI device ID and searches the table by `pdev->subsystem_device`.

## Control Flow

The lookup first requires `pdev->device` to equal `PCI_DEVICE_ID_CISCO_VIC_FC`. It then iterates until the sentinel entry or a subsystem ID match. On success it returns zero and stores pointers to the matching generic description and subsystem model string. On unsupported device or no match, it sets outputs to `NULL` for no match and returns nonzero.

## Dependencies

The file depends on PCI IDs and `struct fnic_pcie_device` declarations from `fnic.h`, plus kernel module/mempool/slab/PIC includes that are broader than the lookup itself requires.

## Integration Points

`fnic_probe()` calls `fnic_get_desc_by_devid()` early. A successful lookup logs the model and copies `subsys_desc` into `fnic->subsys_desc` for FDMI reporting. A failed lookup leaves `subsys_desc_len` zero and logs an unknown model with the raw subsystem ID.

## Risks

The lookup uses `memcmp()` over the two-byte subsystem field instead of direct integer comparison; it works for same-size short comparisons but is more obscure than necessary. The function only accepts `PCI_DEVICE_ID_CISCO_VIC_FC`, while the main PCI ID table matches `PCI_DEVICE_ID_CISCO_FNIC`; correctness depends on constants in headers. Adding new adapters requires updating this table or probe will still work but FDMI/model reporting will show unknown.

## Test/Build Signals

Build should catch missing PCI ID constants or struct layout changes. Runtime checks are simple: probe known subsystem IDs and confirm model logs/FDMI model strings, then probe an unknown subsystem and confirm graceful fallback without aborting adapter initialization.
