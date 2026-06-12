# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_pci_id_tbl.h

## Purpose
`ena_pci_id_tbl.h` defines Amazon ENA PCI vendor/device identifiers and the PCI device id table consumed by the ENA PCI driver.

## Important APIs/data structures
The file defines `PCI_VENDOR_ID_AMAZON` when not already provided, device ids for ENA PF, LLQ PF, VF, LLQ VF, and a reserved id, plus `ENA_PCI_ID_TABLE_ENTRY(devid)` as a helper macro. `ena_pci_tbl[]` is a `struct pci_device_id` array terminated by an empty entry.

## Control flow
There is no runtime control flow in this header. During module registration, the PCI core uses `ena_pci_tbl[]` to match devices and call `ena_probe()` from `ena_netdev.c`.

## Dependencies
The table depends on PCI core macros such as `PCI_DEVICE()` and `struct pci_device_id`, expected to be available through the including C file's PCI headers.

## Integration points
`ena_netdev.c` includes this header, exports the table through `MODULE_DEVICE_TABLE(pci, ena_pci_tbl)`, and assigns it to `ena_pci_driver.id_table`.

## Risks
Missing or incorrect ids prevent device binding. Adding ids without corresponding feature compatibility in the driver can bind unsupported hardware. The header-level `static const` table is appropriate for inclusion by a single C file; including it in multiple compiled units would create multiple private tables.

## Test/build signals
Build signal is successful compilation of `ena_netdev.c` and generated module alias data. Runtime signal is PCI modalias matching ENA hardware and `ena_probe()` being invoked for the listed Amazon device ids.
