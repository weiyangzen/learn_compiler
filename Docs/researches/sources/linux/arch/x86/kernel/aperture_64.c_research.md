# Research: sources/linux/arch/x86/kernel/aperture_64.c

## Purpose
This file repairs or synthesizes the AMD GART aperture memory hole very early in boot. It compensates for broken firmware that leaves the aperture unset, inconsistent, too small, or overlapping RAM, especially across kexec/kdump scenarios.

## Important APIs/Data Structures
- Early validation: `early_gart_iommu_check()`.
- Main aperture setup: `gart_iommu_hole_init()`.
- Helpers: `allocate_aperture()`, `search_agp_bridge()`, `read_agp()`, `exclude_from_core()`, and `parse_gart_mem()`.
- State includes `gart_iommu_aperture`, `gart_iommu_aperture_disabled`, `fallback_aper_order`, `fallback_aper_force`, `fix_aperture`, and the vmcore/kcore exclusion trackers.

## Control Flow
- `early_gart_iommu_check()` runs before normal PCI initialization, scans AGP and northbridge aperture state, optionally reserves overlapping E820 RAM for the aperture, and can disable conflicting GART apertures before a second kernel uses them unsafely.
- `gart_iommu_hole_init()` performs the full policy decision: validate current northbridge aperture settings, compare them across nodes, compare against AGP bridge state, optionally allocate a new naturally aligned low-4G hole with memblock, exclude it from vmcore/kcore, and finally program each northbridge with the selected aperture base and size.
- When a synthetic aperture is chosen, the file also records resume information through `set_up_gart_resume()`.

## Dependencies
- Early direct PCI config access, AMD northbridge bus/device ranges, memblock allocation, E820 editing, crash-dump helpers, and GART/IOMMU platform hooks.

## Integration Points
- Successful setup marks GART IOMMU presence and assigns `x86_init.iommu.iommu_init = gart_iommu_init`.
- `amd_nb.c` and `amd_gart_64.c` consume the northbridge/aperture state this file establishes.
- vmcore/kcore readers depend on the exclusion callbacks when the aperture overlaps RAM.

## Risks
- The aperture must be naturally aligned below 4 GiB; failure to find space can panic when the system really needs the aperture.
- Kexec/kdump is a primary hazard: stale first-kernel aperture state can corrupt memory in the second kernel if not reserved or disabled correctly.
- AGP-bridge and northbridge aperture disagreement is treated as firmware breakage and forces repair logic.

## Test/Build Signals
- `early_param("gart_fix_e820", ...)` changes one repair mode.
- The file emits detailed `pr_info()/pr_err()` diagnostics about discovered apertures and fallback allocation.
- Crash-dump configurations add vmcore/kcore integration paths, so those builds exercise more of the file.
