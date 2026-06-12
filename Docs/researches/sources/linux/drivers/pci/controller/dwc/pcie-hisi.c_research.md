# Research: sources/linux/drivers/pci/controller/dwc/pcie-hisi.c

## Purpose
This file implements HiSilicon “almost ECAM” PCIe config-space support for HIP06/HIP07-style controllers. Unlike most files in this group, it is not a DWC glue driver using `struct dw_pcie`; it supplies custom `pci_ecam_ops` that map the Root Complex's own config registers separately while using generic ECAM for downstream buses.

## Important APIs/data structures
`struct hisi_pcie` stores the remapped RC config register base. The main APIs are `hisi_pcie_map_bus()`, `hisi_pcie_rd_conf()`, `hisi_pcie_wr_conf()`, `hisi_pcie_init()` for ACPI quirk use, and `hisi_pcie_platform_init()` for DT platform use. It exports `const struct pci_ecam_ops hisi_pcie_ops` under ACPI quirk builds.

## Control flow
Config accesses on the root bus are constrained to device slot 0. Root-bus reads and writes use 32-bit generic config access against the separate RC base; downstream buses use normal ECAM mapping and generic access. ACPI initialization locates a matching `HISI0081` resource by segment, remaps it as config space, and stores it in `cfg->priv`. DT platform initialization gets `reg[1]`, remaps it, and stores the same private state.

## Dependencies
The file depends on Linux PCI ECAM helpers, generic PCI config accessors, ACPI PCI root data, the local PCI host common probe path, and platform resources.

## Integration points
For DT, compatible strings `hisilicon,hip06-pcie-ecam` and `hisilicon,hip07-pcie-ecam` point at `hisi_pcie_platform_ops`, and `pci_host_common_probe` instantiates the host bridge. For ACPI, `hisi_pcie_ops` can be used by PCI quirks to initialize the special mapping.

## Risks
The driver intentionally hides root-bus slots other than 0, so malformed topology assumptions would make devices invisible. ACPI resource discovery depends on a `HISI0081` device with a UID matching the PCI segment. Platform init requires a second memory resource.

## Test/build signals
Build coverage depends on `CONFIG_PCI_HISI` and ACPI quirk combinations. Runtime signals include successful RC base remap, only slot 0 visible on the root bus, normal ECAM access on child buses, and platform probe through `hisi-pcie-almost-ecam`.
