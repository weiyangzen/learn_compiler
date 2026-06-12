# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_sideband.h

## Purpose
`vlv_sideband.h` provides inline convenience wrappers for Valleyview/Cherryview IOSF sideband units used by display and power code. It hides unit IDs and lock masks behind named BUNIT, CCK, CCU, DPIO, FLISDSI, NC, and PUNIT accessors.

## Important APIs/Data Structures
- Lock helpers: `vlv_bunit_get/put()`, `vlv_cck_get/put()`, `vlv_ccu_get/put()`, `vlv_dpio_get/put()`, `vlv_flisdsi_get/put()`, `vlv_nc_get/put()`, and `vlv_punit_get/put()`.
- Read/write helpers wrap `vlv_iosf_sb_read()` and `vlv_iosf_sb_write()` with the appropriate `VLV_IOSF_SB_*` unit.
- DPIO accessors are declared for i915 builds and stubbed otherwise.

## Control Flow
Most functions are one-line inline wrappers. `*_get()` acquires a sideband unit mask, `*_read()`/`*_write()` access a register in that unit, and `*_put()` releases the unit mask. DPIO get/put acquires both DPIO units because callers may select either physical sideband port.

## Dependencies
- Includes `<linux/bitops.h>`, `<linux/types.h>`, `vlv_iosf_sb.h`, and `vlv_iosf_sb_reg.h`.
- Uses `struct drm_device` and `enum dpio_phy` forward declarations.

## Integration Points
- `vlv_dsi.c` uses FLISDSI helpers for rcomp and bandgap reset.
- `vlv_dsi_pll.c` uses CCK helpers to program VLV/CHV DSI PLL registers.
- `vlv_sideband.c` provides the real DPIO read/write implementations under `I915`.

## Risks
- Get/put calls must be balanced by callers; missing puts can leave sideband ownership held.
- Some write helpers return void while PUNIT write returns an `int`, so error propagation is inconsistent across units.
- Non-i915 DPIO stubs return zero or do nothing, suitable for compile isolation but not real hardware access.

## Test/Build Signals
- Compile coverage validates inline users and `I915` guard paths.
- Runtime issues usually show up as sideband access warnings, PLL failure, PHY misprogramming, or power-management anomalies.
