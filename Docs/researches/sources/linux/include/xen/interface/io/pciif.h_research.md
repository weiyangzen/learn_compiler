# Research: sources/linux/include/xen/interface/io/pciif.h

## Purpose
This header defines common shared structures and constants for Xen PCI frontend/backend communication, covering PCI config access, MSI/MSI-X control, and PCIe AER handling.

## Important APIs/Data Structures
`XEN_PCI_MAGIC` identifies the ABI version string. Shared flags include `XEN_PCIF_active`, `XEN_PCIB_AERHANDLER`, and `XEN_PCIB_active`. Operation codes include config read/write, MSI/MSI-X enable/disable, and AER operations. Error constants are `XEN_PCI_ERR_*`. `struct xen_msix_entry` stores vector and entry. `struct xen_pci_op` carries command, error, domain/bus/devfn, config offset/size/value, auxiliary info, and up to `SH_INFO_MAX_VEC` MSI-X entries. `struct xen_pcie_aer_op` carries AER command and target device. `struct xen_pci_sharedinfo` combines flags and the current operations.

## Control Flow
Frontend/backend code exchanges a shared info page. One side fills an operation, marks or observes activity through flags, and the other performs the requested PCI action, writes `err` and any output value, then updates shared state.

## Dependencies
The header is self-contained aside from fixed-width integer types and the surrounding Xen PCI protocol transport, which is not defined here.

## Integration Points
It integrates with PCI passthrough frontends/backends, config-space emulation, interrupt setup, and PCIe AER recovery paths.

## Risks
`XEN_PCI_MAGIC` must be bumped if the ABI changes. MSI-X entry arrays are large and bounded by `SH_INFO_MAX_VEC`; incorrect `info`/entry count handling can overrun logical entries. Device addressing must consistently use PCI segment/domain, bus, and devfn.

## Test/Build Signals
Build signals are struct layout and array size. Runtime signals include config read/write success, MSI/MSI-X enable/disable behavior, AER operation reporting, and correct error propagation for invalid offset, access denial, missing devices, and unsupported operations.
