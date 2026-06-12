# Research: sources/linux/drivers/pci/controller/pcie-aspeed.c

## Purpose
This file implements the ASPEED AST2600 and AST2700 PCIe root complex driver. It handles H2X bridge setup, config-space transactions, per-port clock/PHY/reset bring-up, outbound memory remapping, INTx and MSI interrupt domains, and host bridge registration.

## Important APIs/data structures
`struct aspeed_pcie` stores the host bridge, device, H2X register mapping, syscon regmaps, matched platform data, port list, config TLP tag, root bus number, reset control, INTx/MSI domains, MSI bitmap, and AST2700 MSI-clear workaround flag. `struct aspeed_pcie_port` stores per-port clock, PHY, PERST reset, slot, and list linkage. `struct aspeed_pcie_rc_platform` selects AST2600 or AST2700 setup hooks, mapping hooks, interrupt register offsets, and fixed MSI address.

The PCI config APIs are generation-specific root and child `struct pci_ops` tables. Interrupt support uses `aspeed_intx_domain_ops`, `aspeed_msi_domain_ops`, and `aspeed_msi_parent_ops`.

## Control flow
Probe matches platform data, allocates a host bridge, maps H2X registers, obtains the H2X reset, initializes the mutex, runs SoC-specific setup, maps the first memory window into H2X remap registers, parses child PCI ports from device tree, initializes each port's clock, PHY mode, and PERST, creates INTx and MSI domains, registers cleanup actions, requests the shared parent interrupt, and calls `pci_host_probe()`.

AST2600 setup unlocks AHBC, enables PCIe RC memory mapping, resets H2X, enables RX DMA/MSI/RC paths, sets the TX tag count, and selects AST2600 PCI ops. AST2700 setup programs SCU paths and decode ranges, disables endpoint function, resets H2X, enables direct bridge mode, configures 64-bit prefetch remap, selects AST2700 PCI ops, and enables the double-clear MSI workaround. Config access sends H2X TLP descriptors, polls TX/RX completion bits, extracts sub-dword values, and advances a tag counter.

## Dependencies
The driver depends on platform resources, OF child-node parsing, regmap/syscon, reset controls, clocks, PHY/PCIe PHY APIs, PCI host bridge APIs, IRQ domains, MSI parent library, shared IRQs, and bitfield/TLP helper constants from the PCI headers.

## Integration points
The built-in platform driver matches `aspeed,ast2600-pcie` and `aspeed,ast2700-pcie`. It assigns host `ops` and `child_ops` based on the SoC generation, exposes INTx through a linear domain, exposes MSI/MSI-X through a PCI MSI parent domain, and consumes child nodes with `device_type = "pci"` and valid devfn values as root ports.

## Risks
Config access depends on short polling timeouts and exact H2X status semantics; failures return PCI error responses and can break enumeration. The AST2600 root-port slot is hard-coded to slot 8 while AST2700 accepts only devfn 0 on the root bus. MSI status is split across two 32-bit registers and AST2700 requires a second clear. Incorrect syscon or memory-window data can route DMA or outbound access incorrectly. This local source snapshot has duplicated lines and an extra visible brace near the MSI chip definition, so compile validation is required.

## Test/build signals
Build signals include `builtin_platform_driver(aspeed_pcie_driver)`, the OF match table, and generation-specific PCI ops assignments. Runtime signals include dev_err_probe messages for missing AHBC/PCIECFG, clocks, PHYs, resets, or ports; config TX/RX timeout logs with BDF; MSI/INTx dispatch through the parent IRQ; and successful enumeration after `pci_host_probe()`.
