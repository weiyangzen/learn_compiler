# Research: sources/linux/drivers/pci/controller/pcie-rzg3s-host.c

## Purpose
This file implements the Renesas RZ/G3S and RZ/G3E PCIe root-complex host driver. It manages SoC-specific SYSC control, reset and PHY sequencing, root and child config-space access, inbound/outbound AXI windows, INTx/MSI domains, link speed changes, and noirq suspend/resume.

## Important APIs/Data Structures
`struct rzg3s_pcie_host` contains AXI and PCI config bases, reset arrays, SYSC descriptor, INTx domain, SoC data, MSI state, root-port metadata, a hardware spinlock, and max-link-speed. `struct rzg3s_pcie_soc_data` supplies per-compatible callbacks and reset/SYSC descriptions. `struct rzg3s_pcie_msi` tracks 32 MSI vectors, MSI window DMA memory, a parent domain, and allocation lock. The driver provides root `pci_ops` using generic config access and child `pci_ops` using the AXI request engine.

## Control Flow
`rzg3s_pcie_probe()` allocates the host bridge, maps AXI space, derives the PCI config base, parses the child port vendor/device/refclk, obtains SYSC regmap, selects RC mode, prepares resets, enables runtime PM, and calls `rzg3s_pcie_host_setup()`. Setup programs inbound DMA windows, outbound PCI ranges, IRQ domains/MSI, controller config, PHY/refclk, interrupts, resets, link-up polling, and max-link-speed. Child config access writes bus/dev/function/register and byte-enable fields, selects Type 0/Type 1 read/write, issues the request, polls completion, and reads/writes data. MSI setup allocates a DMA page, finds an enabled inbound AXI window that contains it, aligns the MSI window, configures MSI receive registers, and dispatches pending vectors from `RZG3S_PCI_MSIRS`.

## Dependencies
The driver depends on PCI host bridge APIs, MSI parent-domain helpers, chained IRQ domains, runtime PM, reset controls, clocks, regmap/syscon, OF PCI parsing, DMA mapping, and generic PCI constants from `../pci.h`.

## Integration Points
Device tree compatible data selects RZ/G3S or RZ/G3E reset/SYSC/PHY behavior. `bridge->ops` handles root bus config, while `bridge->child_ops` handles downstream config through the AXI request engine. INTx platform IRQs named `inta` through `intd` become a wired IRQ domain. MSI integrates through `msi_create_parent_irq_domain()`. Suspend/resume tears down and restores power/reset/SYSC state, then reuses host setup with MSI hardware-only callbacks.

## Risks
MSI memory must fall inside an enabled AXI inbound window; otherwise MSI setup fails even if DMA allocation succeeds. Inbound windows must obey power-of-two size, 4 KiB minimum, and no-carry alignment rules, so fragmented DMA ranges can exhaust eight windows. Child config writes smaller than 32 bits use read-modify-write and warn about RW1C corruption. SoC-specific reset ordering and delays are hardware-sensitive. Resume failure leaves the IP in the lowest possible power state rather than recovering fully.

## Test/Build Signals
Build signals include compatible data completeness, reset array sizing, and MSI helper availability under `CONFIG_PCI_MSI`. Runtime signals include `PCIe link status`, MSI setup failures, INTx parse failures, max-link-speed failure notices, and runtime PM/reset errors. Tests should cover both compatible strings, downstream enumeration, config byte/word writes, MSI and INTx, DMA through inbound ranges, link speed limiting, and noirq suspend/resume.
