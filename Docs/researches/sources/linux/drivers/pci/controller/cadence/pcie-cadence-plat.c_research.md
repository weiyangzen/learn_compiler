# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-plat.c

## Purpose
This is the generic Cadence platform driver for non-SoC-specific Cadence PCIe host and endpoint instances. It selects RC or EP behavior from OF match data, initializes PHY/runtime PM, applies a simple CPU-to-bus address fixup, and delegates to the Cadence host or endpoint library.

## Important APIs and Data Structures
`struct cdns_plat_pcie` stores a pointer to the active `struct cdns_pcie`. `cdns_plat_cpu_addr_fixup()` masks CPU addresses with `0x0fffffff`; `cdns_plat_ops` exposes that fixup to common outbound programming. OF data instances mark host versus endpoint mode.

## Control Flow
Probe reads match data, allocates wrapper state, then either allocates a PCI host bridge and initializes `cdns_pcie_rc`, or allocates `cdns_pcie_ep`. Both paths initialize PHYs with `cdns_pcie_init_phy()`, enable runtime PM, get runtime power, and then call `cdns_pcie_host_setup()` or `cdns_pcie_ep_setup()`. On failure it releases runtime PM, disables PHYs, and removes device links. Shutdown runtime-suspends the device, disables runtime PM, and powers down PHYs.

## Dependencies
The driver depends on compatible strings `cdns,cdns-pcie-host` and `cdns,cdns-pcie-ep`, the PHY framework, runtime PM, Cadence common host/endpoint setup, and platform resources consumed by those common setup functions.

## Integration Points
It is a thin wrapper around `pcie-cadence.c`, `pcie-cadence-host.c`, and `pcie-cadence-ep.c`. Host mode integrates with Linux PCI enumeration through the common host bridge setup; endpoint mode integrates through the PCI endpoint framework.

## Risks
The error path returns `0` after cleanup, which can hide setup failures from the platform bus. `cdns_plat_pcie_shutdown()` calls `dev_get_drvdata(dev)` as if it returned `struct cdns_pcie *`, but probe stores `struct cdns_plat_pcie *`; that mismatch is a local hazard visible in this file. The fixed address mask may be inappropriate for platforms with different bus addressing.

## Test and Build Signals
Build is controlled by Cadence platform host/endpoint Kconfig symbols. Runtime tests should cover both compatible strings, missing PHY names, runtime PM failure, host enumeration, endpoint function binding, and shutdown cleanup.
