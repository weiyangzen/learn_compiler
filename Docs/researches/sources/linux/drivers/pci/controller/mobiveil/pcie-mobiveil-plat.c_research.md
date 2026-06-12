# Research: sources/linux/drivers/pci/controller/mobiveil/pcie-mobiveil-plat.c

## Purpose
This file is the generic OF platform wrapper for the Mobiveil AXI PCIe host controller. It allocates the PCI host bridge, initializes Mobiveil private state, and delegates all substantive setup to the shared Mobiveil host layer.

## Important APIs and Data Structures
The key function is `mobiveil_pcie_probe()`. It allocates a `struct pci_host_bridge` with private storage sized for `struct mobiveil_pcie`, stores the bridge pointer in `pcie->rp.bridge`, sets `pcie->pdev`, and calls `mobiveil_pcie_host_probe()`.

## Control Flow
Probe is invoked for the OF match `mbvl,gpex40-pcie`. It allocates the host bridge, retrieves Mobiveil private data via `pci_host_bridge_priv()`, links the root-port bridge and platform device fields, and returns the result of the shared host probe. There is no custom remove path because the driver is registered as a builtin platform driver.

## Dependencies
The file depends on the shared Mobiveil header and host implementation, PCI host bridge allocation, OF matching, and platform device APIs. Kconfig restricts it to OF-capable platforms with PCI MSI support.

## Integration Points
It binds to `mbvl,gpex40-pcie`. Device-tree resources and interrupt details are consumed later by `pcie-mobiveil-host.c`, not by this wrapper. The parent Mobiveil Makefile includes this object when `CONFIG_PCIE_MOBIVEIL_PLAT` is enabled.

## Risks
Because it does not set custom `mobiveil_pab_ops` or `mobiveil_rp_ops`, it relies entirely on default Mobiveil link status and integrated interrupt handling. Any platform requiring custom reset, clocks, power, or link detection would need a different wrapper or extensions.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_PCIE_MOBIVEIL_PLAT`. Runtime signals are those returned by the shared host probe: resource mapping, bridge-header validation, interrupt domain setup, link bring-up, and PCI host enumeration.
