# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/iommu.c

## Purpose
This file provides Tegra VDE IOMMU setup and IOVA mapping helpers. It lets the decoder consume non-contiguous DMA-buf SG tables through a VDE-specific IOVA domain when an IOMMU group is present.

## Important APIs/data structures
Public functions are `tegra_vde_iommu_init`, `tegra_vde_iommu_deinit`, `tegra_vde_iommu_map`, and `tegra_vde_iommu_unmap`. The code uses `struct iommu_domain`, `struct iommu_group`, `struct iova_domain`, and reserved `struct iova` ranges stored in `struct tegra_vde`.

## Control flow
Initialization gets the device IOMMU group, detaches legacy ARM DMA-IOMMU mapping when needed, allocates a paging domain, initializes the IOVA cache/domain, attaches the group, reserves an inaccessible static address range, and reserves the last page to avoid hardware end-address wrap. Mapping allocates an aligned IOVA and maps an SG table with read/write permissions. Unmap removes the IOMMU mapping and frees the IOVA. Deinit frees reservations, detaches, drops the IOVA cache/domain, frees the IOMMU domain, and releases the group.

## Dependencies
The file depends on Linux IOMMU and IOVA APIs and conditionally on `CONFIG_ARM_DMA_USE_IOMMU`. It is optional at runtime: absence of an IOMMU group returns success with `vde->domain` left NULL.

## Integration points
The DMA-buf cache calls map/unmap when `vde->domain` exists. Core probe/deinit calls init/deinit around VDE device lifetime. With no domain, buffer import falls back to direct contiguous DMA addresses.

## Risks
The reserved static range and last-page reservation encode hardware constraints; removing them can allow invalid access or BSEV address wrap. Error paths must free partially reserved IOVAs and detach the group. If no IOMMU is available, sparse SG tables are rejected elsewhere.

## Test/build signals
Build signal is successful linkage with IOMMU/IOVA support. Runtime signals include `vde->domain` present on IOMMU systems, successful SG-table map/unmap for imported buffers, and clean domain teardown with no leaked IOVA reservations.
