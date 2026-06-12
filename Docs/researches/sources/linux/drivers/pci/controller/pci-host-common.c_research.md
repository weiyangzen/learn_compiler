# Research: sources/linux/drivers/pci/controller/pci-host-common.c

## Purpose
This file provides a common library for simple ECAM-based PCI host controller drivers. It parses the config-space resource and bus range, creates a `pci_config_window`, initializes a host bridge, and supplies a remove helper for root-bus teardown.

## Important APIs and Data Structures
Exported APIs are `pci_host_common_ecam_create()`, `pci_host_common_init()`, `pci_host_common_probe()`, and `pci_host_common_remove()`. The main data structures are `struct pci_host_bridge`, `struct pci_config_window`, `struct pci_ecam_ops`, `struct resource`, and `struct resource_entry`.

## Control Flow
`pci_host_common_probe()` obtains ECAM ops from OF match data, allocates a host bridge, and calls `pci_host_common_init()`. Init checks `probe_only`, stores the bridge as platform driver data, creates the ECAM mapping, assigns bridge sysdata and PCI ops, copies optional enable/disable device callbacks from ECAM ops, marks `msi_domain`, and calls `pci_host_probe()`. ECAM creation parses the first `reg` resource, finds the bus resource in bridge windows, calls `pci_ecam_create()`, and registers a devm cleanup action. Remove locks PCI rescan/removal, stops and removes the root bus, and unlocks.

## Dependencies
The file depends on OF address parsing, OF PCI helpers, the PCI ECAM library, platform devices, and PCI host bridge APIs. It exports symbols for use by generic and other ECAM host drivers.

## Integration Points
`pci-host-generic.c` uses this file for its probe and remove callbacks. Other ECAM host drivers can call `pci_host_common_init()` with a custom bridge or ECAM ops. The cleanup action integrates ECAM lifetime with device-managed resources.

## Risks
The helper assumes the first `reg` property is the ECAM aperture and that a bus resource exists in `bridge->windows`. It casts `&ops->pci_ops` to mutable `struct pci_ops *`, so callers must provide stable static ops. MSI domain is always marked true, which assumes firmware/irqdomain setup provides MSI handling elsewhere.

## Test and Build Signals
Build signals include exported symbols resolving for generic ECAM drivers. Runtime signals include successful ECAM window creation, `pci_host_probe()` enumeration, and clean root-bus removal through `pci_host_common_remove()`.
