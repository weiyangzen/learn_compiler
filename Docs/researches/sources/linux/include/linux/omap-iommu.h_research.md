# Research: sources/linux/include/linux/omap-iommu.h

## Purpose
Declares OMAP IOMMU context save/restore and domain activate/deactivate helpers.

## Important APIs/data structures
APIs are `omap_iommu_save_ctx`, `omap_iommu_restore_ctx`, `omap_iommu_domain_deactivate`, and `omap_iommu_domain_activate`, with `-ENODEV`/no-op stubs when `CONFIG_OMAP_IOMMU` is disabled.

## Control flow
Power-management code saves and restores IOMMU context around low-power transitions, while domain management activates or deactivates address spaces around device use.

## Dependencies
Depends on `struct device`, `struct iommu_domain`, and OMAP IOMMU implementation configuration.

## Integration points
Integrates OMAP device power management and the generic IOMMU domain lifecycle.

## Risks
Missing context restore after suspend can break device DMA translations. Callers must handle disabled-config errors from domain activation.

## Test/build signals
Build signals are OMAP PM/IOMMU code compiling with stubs. Runtime signals include devices resuming with valid mappings and domain activation returning success on supported hardware.
