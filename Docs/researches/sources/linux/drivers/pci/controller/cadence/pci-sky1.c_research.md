# Research: sources/linux/drivers/pci/controller/cadence/pci-sky1.c

## Purpose
This file implements the CIX Sky1 Cadence HPA PCIe host wrapper. It uses generic ECAM for configuration space, provides Sky1-specific register-bank offsets and link control callbacks, and delegates the root complex initialization to `cdns_pcie_hpa_host_setup()`.

## Important APIs and Data Structures
`struct sky1_pcie` records Cadence RC pointers, ECAM resources, message region, strap/status bases, and mapped register bases. `sky1_pcie_resource_get()` gathers mandatory platform resources named `reg`, `cfg`, `rcsu_strap`, `rcsu_status`, and `msg`. `sky1_pcie_ops` implements `start_link`, `stop_link`, and `link_up`; link training is toggled in `STRAP_REG(1)`, while link completion is read from the HPA IP register bank debug status. Per-instance `struct cdns_plat_pcie_of_data` is allocated during probe to describe Sky1's HPA register-bank offsets.

## Control Flow
Probe allocates a host bridge and private `cdns_pcie_rc`, maps Sky1 resources, locates the bus resource, creates an ECAM window with `pci_ecam_create()`, and installs generic ECAM ops on the bridge. It marks `rc->ecam_supported`, points `rc->cfg_base` and `rc->cfg_res` at the ECAM window, fills Cadence core state including `msg_res`, `reg_base`, `is_rc`, and HPA register offsets, sets CIX vendor/device IDs, disables inbound map setup with `no_inbound_map`, and finally calls `cdns_pcie_hpa_host_setup()`. Remove only frees the ECAM window.

## Dependencies
The wrapper depends on the Cadence HPA host/common code, the generic PCI ECAM helpers, and platform resources named exactly as expected. The HPA register offsets are local constants for Sky1. The host path also relies on Cadence HPA outbound message-region support via `pcie->msg_res`.

## Integration Points
The `cix,sky1-pcie-host` compatible binds the platform driver. ECAM access is integrated through `bridge->ops` and `bridge->sysdata`, while memory and message outbound windows are configured by the HPA common host code. `no_inbound_map` tells the shared HPA host flow to skip DMA-range inbound BAR setup.

## Risks
The dynamically allocated register-offset table must remain alive for the controller lifetime; it is devm-managed and assigned directly to `cdns_pcie_reg_offsets`. If DT lacks an IORESOURCE_BUS window, probe fails before ECAM setup. Link training control depends on strap register semantics, and the unused `status_base` mapping suggests future or missing status handling. ECAM free is explicit, so additional failure paths must preserve cleanup.

## Test and Build Signals
The file builds when its Kconfig symbol selects the Cadence HPA host library. Practical tests are Sky1 DT probe, ECAM config reads, bridge enumeration, message outbound window use, link train/stop through strap registers, and remove/failure-path checks for ECAM cleanup.
