# Research: sources/linux/drivers/iommu/fsl_pamu_domain.h

## Purpose
This header defines the small private data model used by the Freescale PAMU IOMMU domain implementation.

## Important APIs/Data Structures
`struct fsl_dma_domain` embeds the Linux `struct iommu_domain`, keeps a list of attached `device_domain_info` records, stores the current `stash_id`, and protects domain-local state with `domain_lock`. `struct device_domain_info` links one device/LIODN association to a PAMU domain and is also stored in the device IOMMU private pointer for lookup.

## Control Flow
The header has no direct control flow. Its structures are allocated by `fsl_pamu_domain.c`, populated during attach, traversed during stash updates and detach, and released during domain free.

## Dependencies
It includes `fsl_pamu.h`, which provides the underlying PAMU register and descriptor definitions as well as Linux IOMMU and PCI type dependencies.

## Integration Points
The structures bridge Linux IOMMU domains to PAMU LIODN programming. The domain list is the integration point for per-domain stash updates, while `device_domain_info` ties a `struct device` back to the LIODN and domain used by PAMU.

## Risks
The header exposes only raw structures, so lifetime and locking correctness depend entirely on `fsl_pamu_domain.c`. Multiple LIODNs per device are represented by multiple list entries, but only the first entry is stored in `dev_iommu_priv`.

## Test/Build Signals
Compilation verifies all dependent types are visible. Runtime validation is indirect: device attach/detach must maintain consistent lists and device-private pointers without stale references.
