# Research: sources/linux/drivers/pci/controller/cadence/pci-j721e.c

## Purpose
This file is the TI J721E-family Cadence PCIe wrapper driver. It binds TI K3-compatible host and endpoint controllers, programs TI syscon strap fields for RC/EP mode, link speed, and lane count, manages link-down interrupts, controls optional PERST# and reference clocks, and then delegates common PCIe behavior to the Cadence host or endpoint libraries.

## Important APIs and Data Structures
`struct j721e_pcie` stores wrapper state: Cadence core pointer, optional refclk and reset GPIO, selected mode, lane count, `user_cfg` and `intd_cfg` register bases, and link-down interrupt bit. `struct j721e_pcie_data` is per-compatible data selecting RC/EP mode plus quirks for retrain, detect-quiet timing, FLR disable, byte-access restrictions, max lanes, and link-down status field. `j721e_pcie_ops` provides Cadence callbacks for start/stop/link-up. `cdns_ti_pcie_host_ops` wraps config access so root-bus accesses can use 32-bit access on controllers that do not allow byte writes.

## Control Flow
Probe selects the `j721e_pcie_data`, allocates either `cdns_pcie_rc` through `devm_pci_alloc_host_bridge()` or `cdns_pcie_ep`, maps `intd_cfg` and `user_cfg`, validates `num-lanes`, sets a 48-bit DMA mask, enables runtime PM, and calls `j721e_pcie_ctrl_init()`. That helper deliberately powers the controller off, updates syscon mode/speed/lane strap fields, powers it back on, and optionally enables ACSPCIE reference clock output. Probe then installs the link-state IRQ, initializes PHY and optional refclk/reset for RC mode before `cdns_pcie_host_setup()`, or calls `cdns_pcie_ep_setup()` for EP mode. Remove and noirq suspend/resume reverse or replay these steps, including BAR availability reset before host reinitialization on resume.

## Dependencies
The driver depends on platform resources named `intd_cfg`, `user_cfg`, and the common Cadence `"reg"`/`"cfg"`/`"mem"` resources consumed by delegated setup. It uses syscon/regmap properties `ti,syscon-pcie-ctrl` and optionally `ti,syscon-acspcie-proxy-ctrl`, runtime PM, PHY framework, GPIO descriptors, optional clocks, and Cadence APIs from `pcie-cadence.h`.

## Integration Points
Compatible strings cover J721E, J7200, AM64, J784S4, and J722S host/endpoint variants. RC mode integrates with Linux PCI host bridge scanning through `cdns_pcie_host_setup()`. EP mode integrates with PCI endpoint controller framework through `cdns_pcie_ep_setup()`. Link-down handling is wrapper-specific but only reports and clears the wrapper interrupt.

## Risks
Strap programming is power-state sensitive; changing `j721e_pcie_ctrl_init()` ordering can leave hardware latched with stale mode, speed, or lane values. The byte-access quirk must match SoC data or config-space accesses can fail. Suspend/resume must rebuild link state, PHY state, refclk, reset GPIO, and inbound BAR bookkeeping consistently. Optional syscon properties are partly tolerated for old DT compatibility, so tightening errors can break deployed device trees.

## Test and Build Signals
This file is built by the Cadence/TI PCIe Kconfig entries outside this file and depends at runtime on `CONFIG_PCI_J721E_HOST` or `CONFIG_PCI_J721E_EP`. Useful validation is compile coverage for both modes, DT probe with each compatible family, link-up enumeration, endpoint function bind, link-down IRQ injection, and noirq suspend/resume cycles.
