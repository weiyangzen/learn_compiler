# Research: sources/linux/drivers/iommu/tegra-smmu.c

## Purpose
This file implements the NVIDIA Tegra SMMU integration used by Tegra memory-controller clients. It provides an `iommu_ops` backend that allocates address spaces, programs SMMU page directories/tables, assigns stream groups to ASIDs, and exposes debugfs views for software groups and clients.

## Important APIs/data structures
Core state is held in `struct tegra_smmu`, `struct tegra_smmu_as`, `struct tegra_pd`, `struct tegra_pt`, and `struct tegra_smmu_group`. The main exported lifecycle APIs are `tegra_smmu_probe()` and `tegra_smmu_remove()`. IOMMU operations include `tegra_smmu_domain_alloc_paging()`, `tegra_smmu_domain_free()`, `tegra_smmu_attach_dev()`, `tegra_smmu_map()`, `tegra_smmu_unmap()`, `tegra_smmu_iova_to_phys()`, `tegra_smmu_probe_device()`, `tegra_smmu_device_group()`, `tegra_smmu_of_xlate()`, and `tegra_smmu_def_domain_type()`.

## Control flow
Probe receives Tegra memory-controller metadata, initializes SMMU register state, ASID tracking, hardware limits, debugfs, and registers the IOMMU device. Device discovery resolves an `iommus` phandle into a Tegra SMMU and records a stream group. Domain allocation reserves an ASID and page directory; attach prepares all stream groups referenced by the IOMMU group and writes translation registers; detach/identity attach disables translation for those groups. Mapping allocates second-level tables as needed, writes PTEs/PDEs, and flushes PTC/TLB state. Unmapping clears PTEs, releases page-table use counts, and flushes affected ranges.

## Dependencies
The driver depends on Linux IOMMU core APIs, Tegra memory-controller data structures from `soc/tegra/mc.h`, AHB glue from `soc/tegra/ahb.h`, OF device-tree plumbing, PCI helpers, DMA page allocation helpers from `iommu-pages.h`, debugfs, and MMIO accessors.

## Integration points
Integration happens through the global `tegra_smmu_ops`, the Tegra memory-controller driver calling `tegra_smmu_probe()`, device-tree `iommus` specs, IOMMU groups keyed by stream-group membership, and debugfs files under the SMMU node. The identity domain is used for default identity operation and detach-like transitions.

## Risks
The page-table path is sensitive to ASID reuse, DMA-address validity, PTE/PDE cache maintenance, and partial unmap accounting. Stream-group state is shared with memory-controller client definitions, so bad device-tree IDs or mismatched swgroup tables can silently prevent translation. Locking around page-table mutation and group membership protects concurrent attach/map flows but remains a high-risk area.

## Test/build signals
Build coverage requires Tegra SoC, IOMMU, OF, and memory-controller configuration. Runtime signals include successful IOMMU probe registration, devices entering expected IOMMU groups, debugfs `swgroups`/`clients` output, clean map/unmap DMA use, and absence of SMMU translation faults during client driver operation.
