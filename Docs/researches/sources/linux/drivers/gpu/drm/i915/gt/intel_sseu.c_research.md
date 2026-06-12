# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sseu.c

## Purpose
`intel_sseu.c` discovers, stores, exports, and prints i915 slice/subslice/EU topology. It supports pre-Xe_HP HSW-style slices/subslices and Xe_HP-style DSS bitmaps, computes EU totals, prepares UAPI topology masks, and builds RPCS power-gating requests.

## Important APIs/data structures
- Topology setup: `intel_sseu_info_init()` dispatches by platform to HSW, CHV, BDW, Gen9, Gen11, Gen12, or Xe_HP initialization.
- Query helpers: `intel_sseu_subslice_total()`, `intel_sseu_get_hsw_subslices()`, `intel_sseu_get_compute_subslices()`, and `intel_slicemask_from_xehp_dssmask()`.
- UAPI helpers: `intel_sseu_copy_eumask_to_user()` and `intel_sseu_copy_ssmask_to_user()` serialize topology masks.
- Power gating: `intel_sseu_make_rpcs()` converts requested SSEU state into `GEN8_R_PWR_CLK_STATE` fields.
- Reporting: `intel_sseu_dump()`, `intel_sseu_print_topology()`, and `intel_sseu_print_ss_info()`.

## Control flow
Initialization reads fuse and enable/disable registers for the relevant generation. HSW derives topology from PCI GT level and PAVP fuse EU count. CHV, BDW, Gen9, Gen11, Gen12, and Xe_HP paths read platform-specific slice/subslice/DSS/EU masks, populate `sseu_dev_info`, compute `eu_total`, derive `eu_per_subslice`, and set slice/subslice/EU power-gating capability flags. Xe_HP treats the device as one software slice and merges geometry and compute DSS masks.

`intel_sseu_make_rpcs()` exits for pre-Gen9, optionally replaces the requested SSEU with an i915/perf-pinned configuration, counts requested slices/subslices, applies the Gen11 special two-slice encoding for more than four subslices, and emits slice, subslice, and EU min/max request bits when the hardware supports those power-gating modes.

## Dependencies
The file depends on DRM printing, string helpers, i915 device/runtime info, i915 perf state, engine/GT register definitions, uncore MMIO reads, Linux bitmap helpers, and `copy_to_user()`. It relies heavily on platform macros such as `GRAPHICS_VER_FULL`, `IS_CHERRYVIEW`, `IS_BROADWELL`, `IS_GEN9_LP`, and `HAS_ONE_EU_PER_FUSE_BIT`.

## Integration points
The populated `gt->info.sseu` is consumed by RPS CHV frequency setup, debugfs status/topology printing, UAPI topology queries, context power-gating request construction, and i915/perf exclusive stream handling. The UAPI copy helpers define the byte layout userspace receives for EU and subslice masks.

## Risks
Topology interpretation is generation-specific and depends on fuse bit polarity. Xe_HP DSS masks use bitmap storage while older paths use per-slice bytes, so callers must respect `has_xehp_dss`. UAPI serialization sizes depend on `max_slices`, `max_subslices`, and `max_eus_per_subslice`; inconsistent initialization can expose malformed topology. RPCS encoding has Gen11 limits where some subslice counts cannot be represented directly.

## Test/build signals
No selftest is included directly in this file. Build coverage comes from GT info initialization, debugfs, UAPI query code, i915/perf, and context setup. Runtime checks include `WARN_ON`, `GEM_WARN_ON`, `GEM_BUG_ON`, `MISSING_CASE`, and `drm_WARN_ON`.
