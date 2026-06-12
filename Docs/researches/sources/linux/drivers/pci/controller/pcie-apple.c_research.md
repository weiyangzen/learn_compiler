# Research: sources/linux/drivers/pci/controller/pcie-apple.c

## Purpose
This file implements the Apple SoC PCIe host bridge driver. The hardware is mostly ECAM-compliant after initialization, so the driver focuses on per-port power and reset sequencing, MSI doorbell setup, port interrupt handling, RID-to-SID mappings for IOMMU integration, and common PCI host probing.

## Important APIs/data structures
`struct hw_info` describes per-generation register offsets and RID/SID table capacity for T8103-style and T602x-style controllers. `struct apple_pcie` stores global controller state, MSI allocation bitmap, parent IRQ fwspec, number of vectors, port list, and common lock. `struct apple_pcie_port` stores per-port MMIO, PHY mapping, interrupt domain, SID bitmap, and index.

MSI support uses `apple_msi_domain_ops`, `apple_msi_parent_ops`, and `apple_msi_bottom_chip`. Per-port interrupts use `apple_port_irq_domain_ops` and `apple_port_irqchip`. `apple_pcie_cfg_ecam_ops` wraps common ECAM with Apple-specific `.init`, `.enable_device`, and `.disable_device` hooks.

## Control flow
Probe allocates a host bridge, records hardware data, maps the core base, initializes locks and port list, initializes MSI from `msi-ranges`, and calls `pci_host_common_init()` with Apple ECAM ops. The ECAM init callback iterates available child ports and runs port setup. Port setup obtains PERST GPIO, maps port and optional PHY resources, enables app clock, asserts PERST, negotiates PHY reference clocks, deasserts PERST, waits for readiness, creates the port IRQ domain, configures MSI address and maps, probes RID/SID table size, registers link up/down handlers, starts LTSSM, and waits briefly for link up.

When endpoints are enabled, the host bridge hook finds the root port, maps the endpoint RID through `iommu-map`, allocates a RID/SID table slot, and writes a valid mapping. Disable reverses that mapping. MSI allocation reserves hardware vectors, allocates parent wired interrupts, and composes messages to a fixed doorbell address.

## Dependencies
The driver depends on `pci-host-common`, PCI ECAM helpers, OF IRQ and `msi-ranges` parsing, GPIO descriptors, IRQ domains, MSI parent library, chained IRQ handling, completions, list management, IOMMU mapping properties, and Apple-specific register layouts. The MSI doorbell address is controlled by `CONFIG_PCIE_APPLE_MSI_DOORBELL_ADDR`.

## Integration points
The platform driver matches `apple,pcie` and `apple,t6020-pcie`. It plugs into common PCI host probing through `pci_host_common_init()` and `apple_pcie_cfg_ecam_ops`, uses parent wired interrupt domains for MSI allocation, and programs RID-to-SID mappings needed by the Apple DART/IOMMU path.

## Risks
Per-port setup depends on exact reset, reference-clock, and LTSSM timing. The fixed MSI doorbell address must be excluded from IOVA space and understood by the IOMMU path. RID/SID table capacity is detected by write/read probing, and allocation failure prevents endpoint enablement. Port interrupt trigger types are inferred because hardware does not expose explicit configuration. This local source snapshot includes duplicated line fragments, so build checks are needed.

## Test/build signals
Build signals include `module_platform_driver(apple_pcie_driver)`, `MODULE_DEVICE_TABLE(of, apple_pcie_of_match)`, and common ECAM ops use. Runtime signals include "Link up" and "Link down" per-port logs, warnings when a link does not come up, errors for missing MSI parent domains, debug logs for RID-to-SID mappings, and successful PCI enumeration through common host probing.
