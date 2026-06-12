# Research: sources/linux/drivers/pci/endpoint/functions/pci-epf-test.c

## Purpose
`pci-epf-test.c` implements the `pci_epf_test` endpoint function driver used to validate PCI endpoint controller functionality from a root-complex host. It exposes a BAR-resident command/status register block that lets the host request IRQ generation, host memory reads and writes, memory copies, MSI-backed doorbell setup, and BAR subrange mapping tests.

## Important APIs/Data Structures
The central state is `struct pci_epf_test`, which stores BAR virtual addresses, selected test register BAR, DMA channels, endpoint-controller feature data, configurable BAR sizes, delayed command work, and doorbell BAR metadata. The host ABI is `struct pci_epf_test_reg`, a packed little-endian register layout with command, status, source/destination addresses, transfer size, checksum, IRQ fields, capability bits, and doorbell metadata.

Important APIs include `pci_epf_register_driver()`, `pci_epc_get_features()`, `pci_epf_alloc_space()`, `pci_epc_set_bar()`, `pci_epc_mem_map()`, `pci_epc_raise_irq()`, `pci_epc_set_msi()`, `pci_epc_set_msix()`, `pci_epf_alloc_doorbell()`, and DMAengine helpers. The driver also provides configfs attributes for per-BAR test sizes.

## Control Flow
Module init creates the `kpcitest` workqueue and registers the EPF driver. Probe allocates `struct pci_epf_test`, attaches the generic test header, initializes default BAR sizes, and installs EPC event callbacks. Bind selects the first free BAR for the test register block, stores EPC features, and allocates BAR memory.

When EPC init arrives, the driver attempts DMA channel setup, writes the endpoint config header, publishes capability bits into the test register block, sets BARs, and configures MSI/MSI-X if supported. If the EPC does not provide link-up notification, the command worker starts immediately; otherwise it starts on link-up. The delayed worker polls `reg->command`, clears command/status, performs the requested operation, raises the requested IRQ, and requeues itself.

Read/write/copy commands map remote PCI addresses through `pci_epc_mem_map()`, perform DMA or CPU copy, maintain CRC status, and unmap every segment. Doorbell setup allocates platform MSI doorbells, requests an IRQ, aligns the MSI message address to a BAR, and temporarily maps a BAR to the doorbell target. BAR subrange setup swaps two half-BAR submaps and writes deterministic signatures for host-side verification.

## Dependencies
The file depends on the PCI endpoint core, endpoint controller ops, endpoint configfs support, DMAengine, MSI support, CRC32, random data generation, and Linux workqueues. It assumes the host-side test driver understands the register ABI and command/status bits.

## Integration Points
It is instantiated through the EPF bus name `pci_epf_test`, normally via configfs. EPC drivers integrate through feature reports and ops for BAR programming, address mapping, IRQ raising, MSI/MSI-X setup, dynamic inbound mapping, and optional link notifications. The host test client coordinates through the chosen BAR and receives completion via INTx, MSI, or MSI-X.

## Risks
The command ABI is shared memory and relies on polling and little-endian fields, so stale command/status ordering would break host coordination. DMA path correctness depends on channel capability selection and proper map/unmap cleanup on partial failure. Doorbell support has a single-EPF limitation in the MSI helper and temporarily overwrites a BAR mapping, making restore errors visible to later tests. Subrange testing requires EPC support for both dynamic inbound mapping and subrange mapping.

## Test/Build Signals
Build signals include successful compilation of the `pci_epf_test` EPF driver and availability of symbols from `pci-epf-core.c`, `pci-epc-core.c`, `pci-epc-mem.c`, and `pci-ep-msi.c`. Runtime test signals are host-observed status bits such as `STATUS_READ_SUCCESS`, `STATUS_WRITE_SUCCESS`, `STATUS_COPY_SUCCESS`, `STATUS_IRQ_RAISED`, `STATUS_DOORBELL_*`, `STATUS_BAR_SUBRANGE_*`, CRC matches, and kernel logs reporting transfer rates.
