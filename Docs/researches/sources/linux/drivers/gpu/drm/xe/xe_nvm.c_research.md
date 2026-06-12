# Research: sources/linux/drivers/gpu/drm/xe/xe_nvm.c

## Purpose
`xe_nvm.c` creates an auxiliary `intel_dg_nvm` device for platforms with GSC NVM access. It describes NVM regions, maps BAR subresources, determines write-protection behavior, and cleans up the auxiliary device.

## Important APIs/Data Structures
The file defines NVM BAR offsets/sizes, region names for descriptor/GSC/padding/OptionROM/DAM regions, and helpers for release, writable override detection, non-posted erase detection, and devm cleanup. The exported API is `xe_nvm_init()`.

## Control Flow
`xe_nvm_init()` exits early when the platform lacks GSC NVM or is an SR-IOV VF. It allocates `intel_dg_nvm_dev`, fills region and BAR resource descriptors relative to PCI BAR0, initializes the auxiliary device, adds it, stores it in `xe->nvm`, and registers devm cleanup. Cleanup deletes and uninitializes the auxiliary device and clears `xe->nvm`.

## Dependencies
The implementation depends on `linux/intel_dg_nvm_aux.h`, PCI resources, Xe device state, MMIO reads, pcode/GSC registers, and SR-IOV role checks.

## Integration Points
The auxiliary device lets the separate Intel DG NVM driver bind to Xe-owned NVM resources. Platform-specific writable override reads GSC firmware-status or pcode scratch registers through root tile MMIO.

## Risks
Unknown platforms in writable override log an error and return permissive override state. Resource ranges are hardcoded and must match hardware BAR layout. VFs are intentionally denied access. `xe->nvm` lifetime relies on auxiliary-device release and devm cleanup ordering.

## Test/Build Signals
Build requires the Intel DG NVM auxiliary interface. Runtime signals include successful auxiliary init/add, `drm_info()` when NVM access is overridden by jumper, and error logs if auxiliary setup fails.
