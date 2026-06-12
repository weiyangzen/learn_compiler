# Research: sources/linux/drivers/gpu/drm/i915/selftests/intel_uncore.c

## Purpose
This file validates i915 uncore forcewake and shadow-register metadata. Mock tests check static tables for ordering, range validity, and watertightness; live tests check platform-loaded forcewake tables and, when explicitly enabled, forcewake read behavior on real GT engines.

## Important APIs/data structures
`intel_fw_table_check()` validates `intel_forcewake_range` arrays. `intel_shadow_table_check()` validates `i915_mmio_range` arrays for gen8/gen11/gen12/DG2/MTL/XeLPM+ shadowed registers. Public entry points are `intel_uncore_mock_selftests()` and `intel_uncore_live_selftests()`. `live_forcewake_ops()` uses `intel_uncore_forcewake_for_reg()`, forcewake domains, runtime PM wakerefs, and raw MMIO reads.

## Control flow
Mock selftests iterate all known forcewake tables, then all shadow tables, failing early on malformed ordering or alignment. Live selftests run `live_fw_table()` and `live_forcewake_ops()` through `intel_gt_live_subtests()`. The live forcewake path skips VLV/CHV and is gated behind `CONFIG_DRM_I915_SELFTEST_BROKEN`, then tests a platform-appropriate engine register under and after forcewake.

## Dependencies
The file depends on `i915_selftest.h`, `gt/intel_gt.h`, uncore forcewake tables, MMIO range tables, runtime PM, GT engine iteration, and forcewake wait helpers.

## Integration points
It is part of the i915 selftest suite and protects table data consumed by normal uncore register access.

## Risks
Live forcewake checks are intentionally unreliable across generations and can be disturbed by external powerwell users. Table tests can miss semantic mistakes if a range is well ordered but assigned to the wrong domain.

## Test/build signals
Mock success means the static range tables are structurally sane. Live success means the selected forcewake register path behaves as expected on the running hardware.
