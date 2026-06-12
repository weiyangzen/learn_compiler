# Research: sources/linux/drivers/pci/controller/pcie-altera.c

## Purpose
This file implements the Altera/Intel FPGA PCIe root-port host controller for multiple IP generations. It provides custom config-space TLP generation for older controllers, direct root-port and endpoint config paths for newer Stratix/Agilex variants, INTx interrupt domains, link retraining, and PCI host bridge registration.

## Important APIs/data structures
`struct altera_pcie` stores platform state, CRA and HIP mappings, IRQ, root bus number, INTx domain, bus range, and the matched `struct altera_pcie_data`. `struct altera_pcie_ops` abstracts per-generation link status, TLP read/write, root-port config, endpoint config, and root-port ISR behavior. `struct altera_pcie_data` selects TLP encodings, capability offsets, version, and Agilex interrupt offsets.

## Control flow
Probe allocates a host bridge, gets match data, maps `Cra` and optionally `Hip`, installs a chained root-port ISR, creates an INTx domain, clears/enables interrupts for v1/v2 or enables AER interrupting for v3, assigns `bridge->sysdata`, `bridge->busnr`, and `bridge->ops`, then calls `pci_host_probe()`. Remove stops and removes the root bus and tears down IRQ state.

Config reads and writes reject hidden root-port BAR0 and invalid devices, then route through generation-specific operations. V1 and v2 build config read/write TLP headers, transmit them, poll completion packets, and extract or align data. V2 direct root-port config accesses use the HIP-mapped root-port config window. V3 direct config accesses use Agilex BDF and target-type registers for endpoints and direct root-port offsets for the root port. Link retraining starts at Gen1 for compatibility and later retrains to faster speeds when supported.

## Dependencies
The driver depends on PCI host bridge APIs, generic PCI constants, platform MMIO resources, OF matching, IRQ domains, chained IRQ handling, jiffies/udelay polling, bitfield helpers, and hardware-specific CRA/HIP register layouts. MSI support is not implemented here and is expected from a separate MSI controller when present.

## Integration points
The platform driver matches `altr,pcie-root-port-1.0`, `altr,pcie-root-port-2.0`, and the v3 `f-tile`, `p-tile`, and `r-tile` compatibles. It exposes standard PCI host bridge config callbacks through `altera_pcie_ops` and INTx lines through a linear irqdomain using `pci_irqd_intx_xlate`.

## Risks
Config access is highly generation-specific and depends on correct TLP formatting, byte enables, completion parsing, and root bus tracking. The root port BAR0 is hidden because hardware uses it for translation/MSI behavior, so changing that policy would affect resource assignment. Link retraining has timeout paths and may leave endpoints at lower speed. This local source snapshot contains duplicated lines and one visibly duplicated function-signature fragment, so compile validation is mandatory.

## Test/build signals
Build signals include `module_platform_driver(altera_pcie_driver)`, `MODULE_DEVICE_TABLE(of, altera_pcie_of_match)`, and successful compilation of all generation-specific ops. Runtime signals include link retrain timeout or link-up timeout messages, "unexpected IRQ" rate-limited INTx/AER messages, successful endpoint config reads after TLP completion, and PCI enumeration after `pci_host_probe()`.
