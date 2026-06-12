# Research: sources/linux/include/linux/pci-epc.h

## Purpose
Defines the PCI endpoint controller core interface, including controller operations, memory window management, BAR capability description, endpoint-function attachment, interrupt setup, link state notifications, and EPC memory allocation/mapping helpers.

## Important APIs/Data Structures
`enum pci_epc_interface_type` distinguishes primary and secondary interfaces, with `pci_epc_interface_string()` for display. `struct pci_epc_map` describes aligned mapping of root-complex PCI address ranges into EPC memory. `struct pci_epc_ops` is the controller driver operation table for config header writes, BAR setup, address mapping, MSI/MSI-X, IRQ raising, MSI IRQ mapping, link start/stop, and feature discovery. `struct pci_epc_mem_window`, `struct pci_epc_mem`, and `struct pci_epc` describe controller memory and core state. BAR descriptions use `enum pci_epc_bar_type`, reserved-region types, `struct pci_epc_bar_rsvd_region`, `struct pci_epc_bar_desc`, and `struct pci_epc_features`.

## Control Flow
Endpoint controller drivers create an EPC with `pci_epc_create()` or devm form, initialize memory windows, and expose features. EPF objects are added/removed, headers and BARs are programmed, outbound mappings are established, MSI/MSI-X counts are set, IRQs are raised, and the link is started/stopped through core wrappers around `pci_epc_ops`. Memory helpers allocate EPC address space and map/unmap root-complex PCI ranges.

## Dependencies
Includes `linux/pci-epf.h` and therefore depends on endpoint function types, PCI BAR constants, configfs, devices, mutexes, bitmaps, resources, and module ownership.

## Integration Points
EPC hardware drivers implement `pci_epc_ops`; EPF drivers consume the wrapper APIs to configure endpoint functions. ConfigFS uses the `group` field, and endpoint notifications deliver link/init/bus-master events to EPFs.

## Risks
Controller operations are serialized by locks but still depend on correct function/vfunction numbering and BAR capabilities. BAR_RESERVED regions must not be reprogrammed by normal EPF logic. Dynamic/subrange mapping flags must match hardware or inbound mapping can corrupt address translation.

## Test/Build Signals
Build coverage should toggle `CONFIG_PCI_ENDPOINT`. Runtime signals include EPC creation, EPF binding, BAR programming/clearing, MSI/MSI-X setup, IRQ raising, link up/down notification, and memory map/unmap tests.
