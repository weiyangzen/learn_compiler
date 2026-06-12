# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_clock.c

## Purpose

This file implements Valleyview/Cherryview-style clock readout helpers for display-related clocks accessed through the CCK sideband. It provides HPLL VCO, raw display reference clock, CZ clock, CD clock, and GPLL reference clock frequencies in kHz.

## Important APIs/Data Structures

- Public functions:
  - `vlv_clock_get_hpll_vco(struct drm_device *drm)` reads SKU fuse bits and caches the HPLL VCO frequency in `display->vlv_clock.hpll_freq`.
  - `vlv_clock_get_hrawclk(struct drm_device *drm)` reads `CCK_DISPLAY_REF_CLOCK_CONTROL` using HPLL as the reference.
  - `vlv_clock_get_czclk(struct drm_device *drm)` reads and caches `CCK_CZ_CLOCK_CONTROL`.
  - `vlv_clock_get_cdclk(struct drm_device *drm)` reads `CCK_DISPLAY_CLOCK_CONTROL`.
  - `vlv_clock_get_gpll(struct drm_device *drm)` reads `CCK_GPLL_CLOCK_CONTROL` using CZ clock as the reference.
- Private helper:
  - `vlv_clock_get_cck()` acquires CCK access, reads a divider register, warns if a frequency change is in progress, and returns `DIV_ROUND_CLOSEST(ref_freq << 1, divider + 1)`.
- Cached fields:
  - `display->vlv_clock.hpll_freq`
  - `display->vlv_clock.czclk_freq`

## Control Flow

`vlv_clock_get_hpll_vco()` lazily initializes `hpll_freq`. On the first call it acquires CCK, reads `CCK_FUSE_REG`, masks `CCK_FUSE_HPLL_FREQ_MASK`, maps the fuse index through `{800, 1600, 2000, 2400}` MHz, stores kHz, and logs the value. Later calls return the cached value.

`vlv_clock_get_cck()` is the common register-divider path. It acquires the sideband, reads the target CCK register, releases the sideband, extracts `CCK_FREQUENCY_VALUES`, warns if `CCK_FREQUENCY_STATUS` does not match the divider shifted by `CCK_FREQUENCY_STATUS_SHIFT`, and computes the resulting clock from the reference.

`vlv_clock_get_hrawclk()`, `vlv_clock_get_cdclk()`, and `vlv_clock_get_gpll()` call the common helper directly. `vlv_clock_get_czclk()` adds lazy caching around the common helper and logs the cached CZ clock.

## Dependencies

The file depends on DRM logging, `intel_display_core.h` for `to_intel_display()`, `intel_display_types.h` for display state storage, `vlv_clock.h` for declarations, and `vlv_sideband.h` for CCK register constants and `vlv_cck_get/read/put()`.

## Integration Points

- Display clock initialization and diagnostics can query these helpers for platform clock rates.
- HPLL and CZ clock values are cached in `struct intel_display`, so multiple users share the same readout result.
- The CCK sideband accessors serialize hardware register access outside this file.

## Risks

- A file-level FIXME notes that lazy caching relies on the first calls happening when CCK registers can be read reliably. If the first call happens in an invalid power/access state, the cache may store a bad value.
- `vlv_clock_get_hpll_vco()` indexes a four-entry table from fuse bits; correctness depends on `CCK_FUSE_HPLL_FREQ_MASK` yielding a valid index.
- `vlv_clock_get_cck()` warns but still returns a computed value if a frequency change is in progress, so callers may see transient frequencies.

## Test/Build Signals

- Build signal is successful compilation with the `I915` path that provides sideband declarations.
- Runtime signals include `drm_dbg_kms()` clock-rate messages and `drm_WARN()` reports for in-progress frequency changes.
- Hardware validation should compare reported hrawclk/czclk/cdclk/gpll against expected VLV/CHV platform values during display bring-up.
- No build or test command was run for this documentation-only research item.
