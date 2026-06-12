# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_pci.c

## Purpose

This file is the PCI bus glue for the STMMAC Ethernet driver. It allocates and initializes `plat_stmmacenet_data` for PCI-discovered MACs, maps the device BAR, fills `stmmac_resources`, and hands ownership to the common STMMAC core through `stmmac_dvr_probe()`.

## Important APIs/data structures

`struct stmmac_pci_info` holds a per-device `setup()` callback. `common_default_data()`, `stmmac_default_data()`, and `snps_gmac5_default_data()` populate common GMAC, legacy GMAC, and Synopsys GMAC5 platform defaults. The PCI ID table maps synthetic STMMAC, STMicro MAC, and Synopsys GMAC5 IDs to those setup callbacks.

The key public kernel integration object is `static struct pci_driver stmmac_pci_driver`, registered with `module_pci_driver()`.

## Control flow

`stmmac_pci_probe()` allocates platform data, MDIO bus data, and safety feature configuration. It enables the PCI device with `pcim_enable_device()`, maps the first non-empty BAR with `pcim_iomap_region()`, enables bus mastering, runs the matched setup callback, sets IRQ and WoL IRQ resources to `pdev->irq`, enables safety-feature bits, assigns PCI suspend/resume callbacks, then calls `stmmac_dvr_probe()`.

`stmmac_pci_remove()` is the inverse bus hook and delegates cleanup to `stmmac_dvr_remove()`.

## Dependencies

The file depends on Linux PCI, DMI, clock-provider declarations, `stmmac.h`, and `stmmac_libpci.h`. It uses managed PCI/device allocation helpers and STMMAC core types such as `plat_stmmacenet_data`, DMA config, AXI config, and safety feature config.

## Integration points

PCI matching selects the setup profile. The file does not implement networking itself; it creates the platform/resource description expected by the shared STMMAC driver. Runtime PM is provided through `stmmac_simple_pm_ops`, while platform suspend/resume callbacks are set to PCI-specific helpers from the STMMAC PCI support layer.

## Risks

Only the first populated BAR is mapped, so unusual PCI functions with multiple relevant BARs would need explicit support. Defaults are board-agnostic: fixed GMII, bus ID 1, and hard-coded queue/DMA/AXI choices may not fit every PCI integration. GMAC5 setup allocates AXI config and enables TSO/PMT/multiqueue features, so a mismatch between advertised PCI ID and hardware capability would surface later in the common probe path.

## Test/build signals

Build coverage requires PCI and the STMMAC PCI object to compile. Runtime signals are successful `pcim_enable_device()`, BAR mapping, and `stmmac_dvr_probe()` completion. Probe failures are returned directly; the only explicit log in this file is the failed-device-enable error.
