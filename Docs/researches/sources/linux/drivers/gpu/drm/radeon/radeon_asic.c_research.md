# Research: sources/linux/drivers/gpu/drm/radeon/radeon_asic.c

## Purpose

`radeon_asic.c` is the Radeon driver's ASIC dispatch table implementation. It binds each supported chip family to a `struct radeon_asic` instance containing function pointers for initialization, reset, suspend/resume, register access, GART/VM operations, rings, interrupts, display, copy engines, surfaces, hotplug, power management, dynamic power management, media clocks, page flips, and related hardware features. It also initializes register aperture accessors and provides a helper to fall back from AGP to PCI/PCIe-style GART handling.

## Important APIs and Data Structures

The file's public functions are:

- `radeon_agp_disable(struct radeon_device *rdev)`: clears `RADEON_IS_AGP`, forces a PCIe or PCI mode flag based on family, swaps GART callbacks for internal PCI/PCIe GART handling on older parts, and sets `rdev->mc.gtt_size` from `radeon_gart_size`.
- `radeon_asic_init(struct radeon_device *rdev)`: initializes register accessors, sets default CRTC and media capability flags, chooses the correct static `struct radeon_asic` table for `rdev->family`, applies per-family feature flags, and honors global `radeon_uvd`/`radeon_vce` disables.

Important private helpers include:

- `radeon_invalid_rreg()` and `radeon_invalid_wreg()`, trap callbacks installed for unsupported register apertures.
- `radeon_register_accessor_init()`, which selects MC, PLL, and PCIe-port register accessor callbacks by chip family.
- `radeon_invalid_get_allowed_info_register()`, a default `-EINVAL` implementation for families without an allow-list query path.

The main data structures are static `struct radeon_asic_ring` descriptors and static `struct radeon_asic` descriptors. Ring descriptors describe IB execution, fence and semaphore emission, command submission parsing, ring tests, IB tests, lockup checks, VM flushes, and read/write pointer access. ASIC descriptors aggregate subsystem callback groups such as `gart`, `vm`, `ring`, `irq`, `display`, `copy`, `surface`, `hpd`, `pm`, `dpm`, and `pflip`.

## Control Flow

`radeon_asic_init()` begins by calling `radeon_register_accessor_init()`. It sets `num_crtc` to one for `RADEON_SINGLE_CRTC`, otherwise two, and clears `has_uvd` and `has_vce`. It then switches on `rdev->family`:

- R100 through RS200 use `r100_asic`.
- R200/RV250/RS300/RV280 use `r200_asic`.
- R300/R350/RV350/RV380 choose between AGP/PCI and PCIe callback tables.
- R420/R423/RV410 use AtomBIOS-oriented callbacks unless no BIOS is present, in which case selected power/backlight callbacks are replaced with legacy versions.
- RS, RV5xx, R6xx, RV7xx, Evergreen, Northern Islands, Southern Islands, and CIK/Kaveri families map to progressively richer tables.
- UVD and VCE capability bits are set for families whose tables include media rings, with explicit device-ID exceptions for RS780/RS880 variants and family exceptions for Hainan/Oland.
- Newer families also set CRTC counts plus clock-gating and power-gating flag masks.
- Unsupported families return `-EINVAL`.

After selection, integrated GPUs clear memory-clock get/set callbacks because memory clocks are not independently controlled. Finally, global `radeon_uvd` and `radeon_vce` settings can force media capability flags off.

`radeon_register_accessor_init()` first installs invalid callbacks, then overrides them in family order. Older families get R100 PLL accessors. R420/RV515 and RS integrated variants get family-specific MC accessors. R600 and later get PCIe-port accessors, with CIK accessors used for Bonaire and later. The order matters because later family tests override broader earlier assignments.

`radeon_agp_disable()` is called when AGP must not be used. It clears AGP state, forces PCIe mode for R600 and later or RV515/RV380/RV410/R423, updates older PCIe GART callback slots where needed, otherwise forces PCI mode with R100 PCI GART callbacks, then sizes GTT from the software GART setting.

## Dependencies

This file depends on Linux console, PCI, and VGA arbitration headers, DRM Radeon UAPI definitions, and local Radeon headers: `atom.h`, `radeon.h`, `radeon_asic.h`, and `radeon_reg.h`. Almost every callback target is declared in `radeon_asic.h` and implemented in family-specific Radeon source files. Runtime behavior depends on `rdev->family`, `rdev->flags`, `rdev->pdev->device`, `rdev->bios`, and global/module settings such as `radeon_uvd`, `radeon_vce`, and `radeon_gart_size`.

## Integration Points

`rdev->asic` is the primary integration point: the rest of the Radeon driver calls through this table instead of directly branching on chip family. Ring setup, command submission, fences, VM updates, IRQ processing, display bandwidth, hotplug, page flips, copy operations, clock management, DPM, and media decode/encode initialization all depend on the selected table. `radeon_agp_disable()` integrates AGP fallback policy with the GART and memory-controller setup paths. Register accessor initialization integrates low-level MMIO helper macros with family-specific register aperture layouts.

## Risks

The largest risk is callback-table mismatch. A wrong table entry can route command submission, fences, GART entries, interrupts, or power management to code for a different hardware generation. In-place mutation of static tables is also notable: the Mac/no-BIOS R420 path modifies fields inside `r420_asic`, so the table is not immutable. AGP disable also mutates `rdev->asic->gart` callbacks, which assumes the selected table can be safely adjusted for that device. Unsupported aperture callbacks intentionally `BUG_ON(1)`, so missing initialization is a hard failure. Capability flags such as `has_uvd`, `has_vce`, CRTC count, clock-gating flags, and power-gating flags must match hardware or later initialization can probe absent engines.

## Test and Build Signals

Build signals are broad because this file references most Radeon family implementations through `radeon_asic.h`; missing callbacks or stale prototypes should fail compilation. Runtime signals include successful `radeon_asic_init()` for every supported `CHIP_*`, correct `-EINVAL` for unsupported families, valid register accessor selection, media engine enablement matching module settings, and successful ring/IB/fence tests through the selected `rdev->asic->ring[]` descriptors. Regression testing should cover AGP fallback, integrated GPU memory-clock callback suppression, no-BIOS R420 behavior, RS780 UVD exceptions, Hainan/Oland media exceptions, and CIK/Kaveri compute/DMA/VCE ring selection.
