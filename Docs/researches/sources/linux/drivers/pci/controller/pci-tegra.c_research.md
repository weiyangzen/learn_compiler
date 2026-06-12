# Research: sources/linux/drivers/pci/controller/pci-tegra.c

## Purpose
This file implements the NVIDIA Tegra PCIe host controller driver for Tegra20, Tegra30, Tegra124, Tegra210, and Tegra186 SoCs. It owns host bridge registration, root-port bring-up, AFI/FPCI address translation, PHY and regulator sequencing, MSI delivery, legacy INTx mapping, runtime/system suspend and resume, and a small debugfs status view.

## Important APIs/data structures
The central state is `struct tegra_pcie`, which stores mapped PADS, AFI, and config windows, clocks, resets, regulators, SoC data, MSI state, and the list of active root ports. `struct tegra_pcie_port` represents one root port with its config-space mapping, lane count, PHYs, optional reset GPIO, and device-tree node. `struct tegra_pcie_soc` and `struct tegra_pcie_port_soc` encode per-SoC register offsets, lane capabilities, PME bits, pad settings, Gen2 support, and hardware workarounds.

The PCI-facing APIs are `tegra_pcie_ops`, `tegra_pcie_map_irq()`, `pci_host_probe()`, and several PCI fixups that repair root-complex class codes and enable relaxed ordering on older controllers. MSI is implemented through `tegra_msi`, `tegra_msi_bottom_chip`, `tegra_msi_domain_ops`, and `tegra_msi_parent_ops`.

## Control flow
Probe allocates a `pci_host_bridge`, records the matched SoC descriptor, parses enabled root-port child nodes and lane topology, acquires regulators, clocks, resets, PHYs, MMIO windows, and interrupts, creates MSI support, enables runtime PM, and then calls `pci_host_probe()`. Runtime resume powers the controller, enables AFI and FPCI, programs translation windows, restores MSI windows, enables PEX clock/reset, powers PHYs, applies pad settings, enables each port, removes ports whose link does not come up, and optionally retrains Gen2 links.

Configuration access uses direct root-port config mappings on bus 0 and a movable 4 KiB endpoint config window for non-root buses. `tegra_pcie_setup_translations()` programs AFI AXI/FPCI BARs for config, I/O, prefetchable memory, non-prefetchable memory, and MSI. MSI interrupts arrive through a chained IRQ handler that scans AFI MSI vector registers, dispatches through the MSI domain, and clears unexpected vectors. Suspend sends PME turnoff to each port, disables ports and interrupts, powers PHYs down, disables clocks and MSI, selects idle pinctrl state, and powers the domain off.

## Dependencies
The driver depends on Linux PCI host bridge APIs, MSI parent domains, IRQ domains, chained IRQ handling, debugfs/seq_file, platform resources, device tree parsing, GPIO descriptors, PHY, regulator, reset, clock, runtime PM, pinctrl PM states, DMA allocation for MSI doorbells, Tegra powergate helpers, and Tegra cpuidle notification hooks. It also depends on child-node properties such as `reg`, `nvidia,num-lanes`, optional reset GPIOs, and regulator supplies.

## Integration points
Device-tree compatibles select SoC descriptors for `nvidia,tegra20-pcie`, `nvidia,tegra30-pcie`, `nvidia,tegra124-pcie`, `nvidia,tegra210-pcie`, and `nvidia,tegra186-pcie`. The platform driver is built in via `builtin_platform_driver(tegra_pcie_driver)`. The host bridge exposes `tegra_pcie_ops` and `tegra_pcie_map_irq()` to the PCI core, exports MSI via a PCI MSI parent irqdomain, and creates `/sys/kernel/debug/pcie/ports` when debugfs is enabled.

## Risks
The controller relies on precise power, reset, PHY, pad, and clock sequencing; ordering changes can leave links down or hang enumeration. Config-space access for endpoints depends on dynamically reprogramming a small AFI window, so concurrent or incorrectly ordered access would be unsafe if PCI core serialization assumptions change. Root-port link probing has long retry loops and may extend boot time when no endpoints are present. MSI uses a DMA page constrained to 32-bit addressing for endpoint compatibility. This local source snapshot also contains duplicated lines in a few places, so build validation is important before treating it as known-good code.

## Test/build signals
Build signals include `builtin_platform_driver(tegra_pcie_driver)`, `MODULE_DEVICE_TABLE(of, tegra_pcie_of_match)`, PCI fixup declarations, and references to `CONFIG_PCI_MSI` and `CONFIG_DEBUG_FS`. Runtime signals include probe logs for lane topology, per-port link-up or link-down messages, AFI error IRQ logs with signatures and FPCI addresses, MSI "unexpected MSI" logs, debugfs port status, and successful PCI enumeration after `pci_host_probe()`.
