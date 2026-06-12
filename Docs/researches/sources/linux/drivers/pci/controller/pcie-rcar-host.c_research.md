# Research: sources/linux/drivers/pci/controller/pcie-rcar-host.c

## Purpose
This file implements the Renesas R-Car PCIe root-complex host driver. It brings up the controller, initializes the SoC-specific PHY, maps PCI host bridge windows, provides PCI config-space access, creates INTx/MSI interrupt support, and handles system sleep resume paths for R-Car H1, Gen2, and Gen3 compatible strings.

## Important APIs/Data Structures
`struct rcar_pcie_host` embeds the shared `struct rcar_pcie`, optional PHY, bus clock, MSI state, and a per-compatible PHY init callback. `struct rcar_msi` tracks 32 MSI vectors, the parent MSI domain, two shared IRQ lines, and locking for allocation and mask registers. The driver exposes `rcar_pcie_ops` for config reads/writes, `rcar_msi_bottom_chip` and `rcar_msi_domain_ops` for MSI, and `rcar_pcie_pm_ops` for resume/noirq resume.

## Control Flow
`rcar_pcie_probe()` allocates a `pci_host_bridge`, enables optional regulators and runtime PM, maps registers and IRQs, enables the bus clock, programs inbound DMA ranges, initializes the selected PHY, initializes the link, enables MSI when configured, and calls `pci_host_probe()`. Config access flows through `rcar_pcie_config_access()`, which special-cases root bus devfn 0 as local config space and uses `PCIECAR`/`PCIECCTLR`/`PCIECDR` for downstream Type 0/Type 1 transactions. Link bring-up runs `rcar_pcie_hw_init()`, sets root-port class/capability fields, enables MSI target registers, starts `CFINIT`, waits for data-link active, and enables INTx. MSI delivery enters `rcar_pcie_msi_irq()`, decodes `PCIEMSIFR`, dispatches the MSI domain, and clears unknown vectors.

## Dependencies
The file depends on common helpers and register definitions from `pcie-rcar.h` and `pcie-rcar.c`. Kernel dependencies include PCI host bridge APIs, IRQ domains, MSI parent-domain helpers, PHY, clocks, regulators, runtime PM, OF address/IRQ parsing, and ARM fault fixup hooks under `CONFIG_ARM`.

## Integration Points
Device tree matching selects H1, Gen2, or Gen3 PHY initialization. The PCI core consumes `bridge->ops = &rcar_pcie_ops` and `bridge->sysdata = host`. MSI integrates through `msi_create_parent_irq_domain()` with `DOMAIN_BUS_PCI_MSI`, while legacy INTx status is enabled in hardware but handled by shared IRQ paths outside the MSI-only handler. Suspend/resume replays inbound ranges, MSI target registers, outbound windows, and link setup.

## Risks
The ARM-only config access workaround and abort handler are fragile and tied to external abort behavior on older SoCs. Config writes smaller than 32 bits use read-modify-write and can interact poorly with RW1C bits. MSI shares two IRQ lines with non-MSI sources, so the handler must return `IRQ_NONE` when no MSI bits are pending. Inbound range splitting is limited by `MAX_NR_INBOUND_MAPS`; too many DMA windows fail probe. Link-down during probe is treated as absent hardware and returns `-ENODEV`, which can hide board-level signal or PHY issues.

## Test/Build Signals
Build coverage comes from the R-Car PCIe host Kconfig/Makefile selection in the surrounding controller tree and `CONFIG_PCI_MSI`/`CONFIG_ARM` variants. Runtime signals include `PCIe link down`, `PCIe xN: link up`, MSI domain creation failures, PHY init failures, and speed-change messages. A useful boot test enumerates a downstream endpoint, verifies config reads/writes, INTx/MSI delivery, suspend/resume, and DMA reachability through the programmed inbound windows.
