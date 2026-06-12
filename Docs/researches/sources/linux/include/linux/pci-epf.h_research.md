# Research: sources/linux/include/linux/pci-epf.h

## Purpose
Defines the PCI endpoint function core interface, including EPF device/driver objects, configuration header data, BAR storage, virtual functions, secondary EPC attachment, endpoint events, and MSI-X/doorbell metadata.

## Important APIs/Data Structures
`enum pci_barno` names endpoint BARs. `struct pci_epf_header` mirrors standard PCI config header fields. `struct pci_epf_ops` defines bind/unbind/configfs callbacks; `struct pci_epc_event_ops` defines EPC event callbacks. `struct pci_epf_driver` wraps probe/remove, device driver, ops, owner, ConfigFS groups, and ID table. `struct pci_epf_bar_submap` and `struct pci_epf_bar` describe BAR memory and optional subrange mappings. `struct pci_epf` is the central endpoint-function object. `struct pci_epf_msix_tbl` describes MSI-X table entries.

## Control Flow
EPF drivers register with `pci_epf_register_driver()`, create or receive EPF objects, allocate/assign/free BAR space, bind/unbind to EPCs, and optionally add/remove virtual EPFs. Driver-private data is attached through `epf_set_drvdata()` and retrieved through `epf_get_drvdata()`.

## Dependencies
Includes configfs, device core, module device tables, MSI, and PCI headers. It forward references EPC features and interface type to avoid a full circular definition with `pci-epc.h`.

## Integration Points
Endpoint function drivers implement emulated PCI functions using this API, while EPC core code consumes `struct pci_epf` state when programming hardware. ConfigFS exposes function creation and configuration, and endpoint MSI doorbell support uses the doorbell fields.

## Risks
BAR allocation must respect EPC alignment/features and distinguish primary vs secondary EPCs. Virtual function numbering and `vfunction_num_map` must be kept consistent. Event callbacks can race with bind/unbind if locking rules are not followed.

## Test/Build Signals
Build signals include EPF driver registration and endpoint configurations. Runtime tests should cover EPF create/destroy, probe/remove, BAR allocation and assignment, PF/VF relationships, secondary EPC attachment, bind/unbind callbacks, and MSI-X table behavior.
