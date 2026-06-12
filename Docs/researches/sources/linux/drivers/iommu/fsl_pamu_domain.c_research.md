# Research: sources/linux/drivers/iommu/fsl_pamu_domain.c

## Purpose
This file connects the Freescale PAMU hardware driver to the Linux IOMMU core. It allocates PAMU domains, attaches devices by LIODN, configures PAACE permissions/stash IDs, implements grouping policy for platform and PCI devices, and registers the `pamu_iommu` device and `iommu_ops`.

## Important APIs/Data Structures
Important state includes `struct fsl_dma_domain`, `struct device_domain_info`, `pamu_iommu`, the domain/device slab caches, `iommu_lock`, and `device_domain_lock`. The IOMMU-facing operations are `fsl_pamu_domain_alloc()`, `fsl_pamu_attach_device()`, `fsl_pamu_iova_to_phys()`, `fsl_pamu_domain_free()`, `fsl_pamu_probe_device()`, and `fsl_pamu_device_group()`. `fsl_pamu_configure_l1_stash()` is a domain-specific API used by Freescale clients.

## Control Flow
`pamu_domain_init()` creates caches, registers sysfs state, and registers `fsl_pamu_ops`. Domain allocation only accepts `IOMMU_DOMAIN_UNMANAGED`, initializes a 64 GiB aperture, and records a default invalid stash ID. Device attach resolves PCI devices to their host controller when needed, reads `fsl,liodn`, records device-domain links, disables/configures/enables each LIODN, and applies permissions through `pamu_set_liodn()`. Platform-domain attach detaches unmanaged domains without restoring true identity mappings.

## Dependencies
It depends on PAMU helpers from `fsl_pamu.h`, device-tree `fsl,liodn`, PCI host-controller helpers from `sysdev/fsl_pci.h`, generic IOMMU core APIs, and platform device infrastructure.

## Integration Points
The file is called from `fsl_pamu_init()` before the PAMU platform device is added. It exposes `fsl_pamu_ops` to the IOMMU core and uses `dev_iommu_priv_get/set()` to track attached LIODNs. PCI grouping integrates with `pci_device_group()` or the PCI controller parent group depending on endpoint partition support.

## Risks
The source contains explicit FIXME notes that PAMU semantics are not a clean fit for modern IOMMU domains: the unmanaged domain does not implement normal map/unmap and detaching can behave like blocking rather than identity. `attach_device()` does not check `kmem_cache_zalloc()` for failure. LIODN values are read as big-endian properties but compared directly in one path.

## Test/Build Signals
Build requires Freescale PCI support, PAMU hardware definitions, and IOMMU core support. Runtime signals include successful `iommu_device_register()`, group assignment, device attach by `fsl,liodn`, and functional stash update through `fsl_pamu_configure_l1_stash()`.
