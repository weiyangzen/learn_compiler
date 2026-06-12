# Research: sources/linux/drivers/pci/endpoint/pci-ep-msi.c

## Purpose
`pci-ep-msi.c` provides endpoint-function doorbell allocation on top of a platform MSI domain owned by the endpoint controller parent device. It captures generated MSI messages so an EPF can expose them through a BAR and receive local IRQ callbacks when a remote peer writes the doorbell.

## Important APIs/Data Structures
The exported APIs are `pci_epf_alloc_doorbell(struct pci_epf *epf, u16 num_db)` and `pci_epf_free_doorbell(struct pci_epf *epf)`. Doorbell state is stored in `epf->db_msg`, an array of `struct pci_epf_doorbell_msg`, and `epf->num_db`. `pci_epf_write_msi_msg()` is the MSI message callback that copies each `struct msi_msg` into the EPF doorbell array.

## Control Flow
Allocation first enforces the current single-EPF limitation by requiring the EPF to be the first entry in the EPC's EPF list. It rejects duplicate allocation, looks up an immutable platform MSI parent domain from the EPC parent device, assigns that MSI domain to the parent, allocates the EPF doorbell message array, and calls `platform_device_msi_init_and_alloc_irqs()`. Each allocated MSI index is converted to a Linux virq with `msi_get_virq()` and stored for the EPF.

Freeing releases all platform MSI IRQs from the EPC parent, frees the doorbell message array, and resets the EPF doorbell fields.

## Dependencies
The file depends on IRQ domains, MSI core APIs, OF MSI mapping, platform MSI helpers, endpoint controller lookup (`pci_epc_get()`/`pci_epc_put()`), endpoint function state, and slab allocation.

## Integration Points
EPF drivers such as the test driver and virtual NTB driver call this helper when they need a remote-write doorbell backed by platform MSI. The allocated `virq` values are then requested by the EPF driver, while the captured MSI message address/data are mapped or reported to a host through endpoint BARs.

## Risks
The explicit TODO and first-EPF check mean multi-EPF controllers cannot safely share this doorbell helper. The helper only supports immutable MSI parent domains and fails on mutable MSI controllers. `pci_epf_write_msi_msg()` looks up the EPC by device name during MSI message composition and silently returns if lookup fails, so missing messages can surface later as unusable doorbells.

## Test/Build Signals
Build signals include availability of platform MSI and IRQ domain APIs. Runtime signals include successful `pci_epf_alloc_doorbell()` return, nonzero `epf->db_msg[i].virq`, populated MSI message address/data fields, successful `request_irq()` by the caller, and cleanup through `platform_device_msi_free_irqs_all()`.
