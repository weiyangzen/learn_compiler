# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_sideband.c

## Purpose
`vlv_sideband.c` implements DPIO-specific IOSF sideband read/write wrappers for Valleyview and Cherryview display PHY access. It maps an abstract `enum dpio_phy` to the correct IOSF sideband unit and performs register access.

## Important APIs/Data Structures
- `vlv_dpio_read(struct drm_device *drm, enum dpio_phy phy, int reg)` reads a DPIO register.
- `vlv_dpio_write(struct drm_device *drm, enum dpio_phy phy, int reg, u32 val)` writes a DPIO register.
- Internal `vlv_dpio_phy_to_unit()` maps `DPIO_PHY0`/other PHYs to `VLV_IOSF_SB_DPIO_2` or `VLV_IOSF_SB_DPIO` on Cherryview, and always `VLV_IOSF_SB_DPIO` otherwise.

## Control Flow
Read/write operations convert `drm_device` to `intel_display`, select the IOSF sideband unit for the requested PHY, then call `vlv_iosf_sb_read()` or `vlv_iosf_sb_write()`. Reads warn if the returned value is `0xffffffff`, a common symptom of invalid or failed sideband access.

## Dependencies
- Includes `intel_display_core.h`, `intel_display_types.h`, `intel_dpio_phy.h`, and `vlv_sideband.h`.
- Depends on the generic IOSF sideband layer declared through `vlv_sideband.h`.

## Integration Points
- Used by DPIO PHY/PLL programming code that needs indexed DPIO access.
- Pairs with `vlv_dpio_get()`/`vlv_dpio_put()` from `vlv_sideband.h`, which acquire/release sideband units around access sequences.

## Risks
- The read warning notes that `0xffffffff` might be a valid value for some registers, so it is diagnostic rather than proof of failure.
- Correct Cherryview PHY mapping is essential; using the wrong `enum dpio_phy` addresses the wrong DPIO unit.
- Callers are responsible for sideband get/put locking discipline; this file does not acquire it around each read/write.

## Test/Build Signals
- Compile coverage requires `CONFIG_DRM_I915` display code.
- Runtime signals include `DPIO PHY%d read reg ... == 0xffffffff` warnings and downstream PHY/PLL programming failures.
