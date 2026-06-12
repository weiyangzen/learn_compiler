# Research: sources/linux/drivers/pci/controller/pcie-altera-msi.c

## Purpose
This file implements MSI support for Altera PCIe systems. It provides a platform MSI controller that maps MSI vector slave writes to Linux IRQs and creates a PCI MSI parent irqdomain for endpoint MSI/MSI-X allocation.

## Important APIs/data structures
`struct altera_msi` stores the used-vector bitmap, allocation mutex, platform device, inner MSI domain, CSR and vector-slave mappings, vector physical base, vector count, and parent interrupt. `altera_msi_parent_ops` advertises PCI MSI/MSI-X support without affinity. `altera_msi_bottom_irq_chip` composes endpoint MSI messages using one vector-slave address per hwirq.

## Control flow
Probe maps the `csr` and `vector_slave` resources, records the vector slave physical address, reads `num-vectors`, creates the MSI parent domain, obtains the parent IRQ, installs `altera_msi_isr()` as a chained handler, and stores driver data. On allocation, the domain finds a free vector, records it, maps it to a Linux IRQ, and enables the corresponding bit in `MSI_INTMASK`. On free, it clears the bitmap and disables the bit.

The chained ISR repeatedly reads `MSI_STATUS`, scans set vector bits, performs a dummy read from each vector-slave location to clear the hardware interrupt, and dispatches the hwirq through the inner domain.

## Dependencies
The driver depends on platform resources, OF matching, MSI parent domains, IRQ domains, chained IRQ handling, generic PCI MSI infrastructure, and Altera hardware registers `MSI_STATUS`, `MSI_ERROR`, and `MSI_INTMASK`.

## Integration points
The platform driver matches `altr,msi-1.0` and registers at `subsys_initcall()` so the MSI domain is available early. Endpoint drivers behind an Altera PCIe host use the domain through `DOMAIN_BUS_PCI_MSI`. The companion Altera host-controller driver can coexist with this separate MSI block.

## Risks
The driver assumes `num-vectors` accurately fits the hardware and the 32-bit mask operations used by the status/mask registers. It supports only one IRQ per allocation despite advertising generic MSI flags. The clear operation relies on the documented dummy read side effect from the vector slave window. No affinity support is exposed.

## Test/build signals
Build signals include `subsys_initcall(altera_msi_init)`, `module_exit(altera_msi_exit)`, and `MODULE_DEVICE_TABLE(of, altera_msi_of_match)`. Runtime signals include successful creation of the MSI domain, absence of "unexpected MSI" rate-limited errors, enabled bits in `MSI_INTMASK`, and working endpoint MSI/MSI-X interrupts.
