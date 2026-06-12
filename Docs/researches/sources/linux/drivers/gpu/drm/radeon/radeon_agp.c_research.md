# Research: sources/linux/drivers/gpu/drm/radeon/radeon_agp.c

## Purpose

`radeon_agp.c` owns Radeon AGP backend setup, mode selection, quirk application, aperture/GTT sizing, and suspend/resume cleanup. When `CONFIG_AGP` is enabled, it acquires the kernel AGP bridge, validates aperture information, chooses a safe AGP speed, enables AGP, and maps AGP aperture information into `rdev->mc`. When AGP is not enabled at build time, initialization is a no-op that returns success.

## Important APIs and Data Structures

The central local data structure is `struct radeon_agpmode_quirk`, which matches a host bridge vendor/device, GPU vendor/device, subsystem vendor/device, and a replacement `default_mode`. `radeon_agpmode_quirk_list` contains platform-specific overrides for known unstable host/GPU combinations.

Important functions are:

- `radeon_agp_head_init(struct drm_device *dev)`: allocates and initializes `struct radeon_agp_head`, finds or temporarily acquires the AGP bridge, copies `agp_kern_info`, rejects unsupported chipsets, and records aperture metadata.
- `radeon_agp_init(struct radeon_device *rdev)`: acquires the AGP backend, validates aperture size, computes and validates AGP mode, applies quirks and the `radeon_agpmode` module setting, enables AGP, and initializes Radeon memory-controller GTT fields from the AGP aperture.
- `radeon_agp_resume(struct radeon_device *rdev)`: re-runs AGP initialization for devices still marked `RADEON_IS_AGP`.
- `radeon_agp_fini(struct radeon_device *rdev)`: releases an acquired AGP backend.
- `radeon_agp_suspend(struct radeon_device *rdev)`: delegates to finalization.

Static helpers wrap backend operations:

- `radeon_agp_head_acquire()`
- `radeon_agp_head_release()`
- `radeon_agp_head_enable()`
- `radeon_agp_head_info()`

## Control Flow

`radeon_agp_head_init()` allocates the Radeon AGP head, tries `agp_find_bridge()`, falls back to `agp_backend_acquire()` plus `agp_copy_info()`, rejects `NOT_SUPPORTED`, initializes the memory list, and caches aperture fields.

`radeon_agp_init()` follows a stricter runtime setup path:

1. Acquire the AGP bridge through `radeon_agp_head_acquire()`.
2. Read bridge info into `struct radeon_agp_info`.
3. Reject apertures smaller than 32 MiB and release the bridge.
4. Start with the backend-supported mode and intersect it with Radeon AGP status for older families up to `CHIP_RV350`; later AGP-to-PCIe bridge chips trust the host mode.
5. Determine whether AGP v3 mode is active, then choose the highest default speed indicated by status bits: v3 chooses 8x or 4x, older AGP chooses 4x, 2x, or 1x.
6. Walk the quirk table and override `default_mode` when host bridge, GPU, and subsystem IDs match.
7. If the global `radeon_agpmode` is positive, validate that it is a legal power-of-two speed for the AGP version; invalid values are logged and replaced with `default_mode`.
8. Clear speed bits from `mode.mode`, set the selected speed bits, and explicitly clear fast writes with `RADEON_AGP_FW_MODE`.
9. Enable AGP through the backend.
10. Copy aperture base and size into `rdev->mc.agp_base`, `gtt_size`, `gtt_start`, and `gtt_end`.
11. For pre-R200 devices, set a hardware workaround bit range in `RADEON_AGP_CNTL`.

Suspend releases the backend; resume reacquires and reinitializes only when the Radeon device still carries `RADEON_IS_AGP`.

## Dependencies

This file depends on Linux PCI and AGP backend APIs, DRM device wrappers, Radeon core structures from `radeon.h`, and Radeon register definitions reached through the included Radeon headers. It uses module/global settings and macros such as `radeon_agpmode`, `RADEON_AGP_STATUS`, `RADEON_AGP_MODE_MASK`, `RADEON_AGPv3_MODE`, `RADEON_IS_AGP`, and chip-family constants. The meaningful implementation is compiled only under `IS_ENABLED(CONFIG_AGP)`.

## Integration Points

The AGP head is part of `rdev->agp`, and successful initialization updates `rdev->mc`, which the memory manager and GART paths use for GTT placement. AGP mode selection interacts with the module parameter `radeon_agpmode`, PCI subsystem IDs, and family-specific register access through `RREG32()`/`WREG32()`. `radeon_agp_resume()` and `radeon_agp_suspend()` integrate with the driver's power-management lifecycle.

## Risks

AGP setup is highly platform-sensitive. Incorrect mode selection can cause hangs, so the quirk table is a critical stability surface. The global `radeon_agpmode` is mutated when invalid, which can affect later devices in a multi-GPU system. Failure paths must release an acquired backend or later suspend/resume cycles can see stale ownership. The aperture-size minimum protects against insufficient GTT space, but disabling AGP after partial initialization depends on callers responding correctly to `-EINVAL`. The code disables fast writes unconditionally, trading performance for stability.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_AGP=y/m` and with AGP disabled, where public entry points still exist. Runtime signals include log messages for AGP acquisition, aperture rejection, illegal mode override, selected GTT range, and resume reinitialization failures. Useful tests exercise quirked PCI IDs, valid and invalid `radeon_agpmode` values for v2 and v3 AGP, apertures below and above 32 MiB, suspend/resume, and the non-AGP build path.
