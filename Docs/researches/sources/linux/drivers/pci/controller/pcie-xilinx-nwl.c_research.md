# Research: sources/linux/drivers/pci/controller/pcie-xilinx-nwl.c

## Purpose
This file implements the Xilinx NWL PCIe bridge host controller. It initializes bridge/ECAM/MSI translation windows, enables PHYs and clocks, handles misc/INTx/MSI message FIFO interrupts, provides ECAM config access, and registers the PCI host bridge.

## Important APIs/Data Structures
`struct nwl_pcie` stores bridge, controller, and ECAM bases with physical addresses, up to four PHYs, IRQ numbers, MSI state, INTx domain, clock, and legacy-mask spinlock. `struct nwl_msi` tracks 64 MSI vectors, the MSI parent domain, allocation lock, and two MSI IRQ lines. Important routines include `nwl_pcie_bridge_init()`, `nwl_pcie_enable_msi()`, `nwl_pcie_init_irq_domain()`, `nwl_pcie_phy_enable()`, and `nwl_pcie_ops`.

## Control Flow
Probe parses `breg`, `pcireg`, and `cfg` resources, installs the chained INTx handler, gets PHYs and clock, enables clock/PHYs, initializes bridge windows and message filtering, creates IRQ domains, enables MSI when configured, and calls `pci_host_probe()`. Bridge init checks BREG and ECAM presence, writes translation bases, disables DMA BAR registers, enables subtractive decode and message filtering, waits for PHY link, maps misc IRQ, clears/enables misc and INTx status/mask bits, and enables bridge config interrupts. MSI setup chains low/high handlers, enables MSII status, sets the MSI base to the PCIe register physical base, and unmasks both MSI banks.

## Dependencies
Dependencies include PCI host bridge and ECAM helpers, IRQ domains/chained IRQs, MSI parent-domain helpers, clocks, PHY, OF address/PCI parsing, and platform IRQ/resource APIs.

## Integration Points
The driver matches `xlnx,nwl-pcie-2.11`. The PCI core uses `bridge->sysdata = pcie` and `nwl_pcie_ops`. Child interrupt-controller nodes provide INTx domain firmware nodes, platform IRQ names `intx`, `misc`, `msi0`, and `msi1` provide parent interrupt lines, and PHY indices represent available lanes.

## Risks
`nwl_pcie_leg_handler()` loops while legacy status remains set but does not clear it directly, relying on child IRQ handling/masking to quiesce the source. MSI high-bank handling dispatches bits without adding 32 to the hwirq, so the high status bank must match hardware/domain expectations carefully. IRQ domain failure after bridge init unwinds PHY/clock but does not explicitly remove chained handlers already installed in parsing. Link wait checks PHY readiness and can fail before full PCIe link-up.

## Test/Build Signals
Build coverage comes from the NWL host driver and `CONFIG_PCI_MSI` branches. Runtime signals include `PHY link never came up`, BREG/ECAM presence errors, misc FIFO/error messages, and link up/down info. Tests should cover ECAM enumeration, misc error reporting, all four INTx lines, MSI vectors in both banks, clock/PHY cleanup on probe failure, and remove-time PHY/clock disable.
