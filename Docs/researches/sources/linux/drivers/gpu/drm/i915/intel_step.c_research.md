# Research: sources/linux/drivers/gpu/drm/i915/intel_step.c

## Purpose
Maps PCI revision IDs or GMD IP stepping fields into normalized Intel graphics and media stepping values stored in runtime device info.

## Important APIs/data structures
Defines per-platform `struct intel_step_info` lookup tables for SKL, KBL, BXT, GLK, ICL, JSL/EHL, TGL, RKL, DG1, ADL, RPL, DG2, and ADL-N variants. Public APIs are `intel_step_init()` and `intel_step_name()`.

## Control flow
`intel_step_init()` first handles GMD ID platforms by converting `intel_ip_version.step` to `enum intel_step`. Older platforms select a revision table through `IS_*` predicates, index by `INTEL_REVID()`, and fall back to the next populated entry or `STEP_FUTURE` for unknown revisions.

## Dependencies
Uses platform macros and runtime info from `i915_drv.h`, DRM logging, and step definitions from `drm/intel/step.h` through the local header.

## Integration points
The normalized step is consumed by platform workarounds, feature checks, and diagnostics that compare stepping values numerically instead of raw PCI revisions.

## Risks
Sparse revision tables can misclassify unknown hardware, especially where stepping values are not monotonic. The GMD conversion assumes four numeric steps per letter as documented in the header.

## Test/build signals
Unknown revisions emit `drm_warn()` and debug fallback messages. A `drm_WARN_ON()` prevents storing `STEP_NONE` after table handling.
