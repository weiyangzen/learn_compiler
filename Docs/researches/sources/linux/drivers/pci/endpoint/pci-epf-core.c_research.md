# Research: sources/linux/drivers/pci/endpoint/pci-epf-core.c

## Purpose
`pci-epf-core.c` implements the PCI Endpoint Function library and `pci-epf` bus. It lets EPF drivers register, lets configfs create EPF devices, binds EPFs to EPCs, manages virtual endpoint functions, allocates/assigns BAR memory, and dispatches EPF driver probe/remove callbacks.

## Important APIs/Data Structures
The primary object is `struct pci_epf`, which carries device identity, header pointer, driver pointer, primary/secondary EPC pointers, BAR arrays, VF links, locks, function numbers, and driver-private data. The bus is `pci_epf_bus_type`; the device type release callback frees the EPF name and object.

Exported APIs include `pci_epf_bind()`, `pci_epf_unbind()`, `pci_epf_add_vepf()`, `pci_epf_remove_vepf()`, `pci_epf_alloc_space()`, `pci_epf_free_space()`, `pci_epf_assign_bar_space()`, `pci_epf_register_driver()`, `pci_epf_unregister_driver()`, `pci_epf_create()`, `pci_epf_destroy()`, and `pci_epf_align_inbound_addr()`.

## Control Flow
Module init registers the `pci-epf` bus. EPF drivers register with required `bind` and `unbind` ops; registration also creates configfs function groups for each ID table entry when endpoint configfs is enabled. Configfs-created EPF devices are matched by ID table name or driver name and probed by the EPF driver.

Binding first validates VF numbering and EPC VF limits for all virtual functions attached to a PF, then invokes each VF driver's bind op and finally the PF bind op, setting `is_bound` flags. On failure, it calls unbind for cleanup. Unbind reverses bound VFs and PF, then drops the driver module reference.

BAR allocation computes the required BAR size from endpoint features, fixed/resizable BAR rules, power-of-two requirements, and controller alignment. It then allocates coherent memory and fills `struct pci_epf_bar`. BAR assignment performs similar size/alignment calculation for caller-provided physical memory.

## Dependencies
The file depends on the Linux device model, DMA coherent allocation, module ownership, endpoint controller feature data, endpoint configfs hooks, and PCI BAR constants.

## Integration Points
EPF function drivers such as `pci_epf_test` and `pci_epf_vntb` register through this library. `pci-ep-cfs.c` creates EPF devices and links VFs using the exported APIs. EPC drivers consume the populated `struct pci_epf_bar` entries through `pci_epc_set_bar()` and related calls.

## Risks
Driver registration does not abort if `pci_epf_add_cfs()` fails after `driver_register()`, so configfs exposure failures may not prevent driver registration. VF bind error handling relies on `pci_epf_unbind()` and correct `is_bound` flags. BAR size calculations must match EPC hardware constraints, especially fixed BARs, 64-bit BARs, and alignment larger than requested size. `pci_epf_align_inbound_addr()` assumes BAR size alignment.

## Test/Build Signals
Build signals include successful bus registration and exported symbols for EPF drivers. Runtime signals include `pci-epf` bus presence, EPF driver probe on configfs-created functions, successful BAR coherent allocation, expected bind/unbind calls, and correct configfs function groups for registered EPF IDs.
