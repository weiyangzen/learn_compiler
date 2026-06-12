# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.h

## Purpose
`rcar_cmm.h` defines the interface between the R-Car DU driver and the optional Color Management Module driver. It also provides no-op or `-ENODEV` stubs when CMM support is not built.

## Important APIs/Data Structures
- `CM2_LUT_SIZE` defines the hardware LUT size as 256 entries.
- `struct rcar_cmm_config` currently contains a single `lut.table` pointer to DRM color LUT data.
- Runtime APIs are `rcar_cmm_init()`, `rcar_cmm_enable()`, `rcar_cmm_disable()`, and `rcar_cmm_setup()`.
- Stubs return `-ENODEV` for init, success for enable/setup, and no-op for disable when `CONFIG_DRM_RCAR_CMM` is disabled.

## Control Flow
- The DU code can call the same functions regardless of configuration.
- When CMM is disabled, `rcar_du_kms.c` treats `-ENODEV` from init as non-fatal and continues probing without CMM support.

## Dependencies
- Uses forward declarations for `struct device` and `struct drm_color_lut`.
- Compile-time behavior depends on `CONFIG_DRM_RCAR_CMM`.

## Integration Points
- Used by `rcar_cmm.c` for implementation and by DU CRTC/KMS code for setup and lifecycle.
- The LUT size is used by CRTC color-management validation and gamma property setup.

## Risks
- The disabled configuration makes enable/setup appear successful after initialization was skipped, so callers must correctly gate CMM use on discovered CMM devices.
- Any future CMM feature added to `struct rcar_cmm_config` must preserve stub behavior and CRTC validation.

## Test/Build Signals
- Build matrix should cover `CONFIG_DRM_RCAR_CMM=y/m/n`.
- Runtime validation includes DU probing both with valid CMM phandles and with CMM disabled.
