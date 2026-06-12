# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sseu.h

## Purpose
`intel_sseu.h` defines the i915 topology model for slices, subslices/DSS, and execution units, plus the public helper API for initialization, UAPI export, power-gating requests, and debug printing.

## Important APIs/data structures
- Constants describe maximum HSW slices, HSW subslices, Xe_HP fuse bits, EUs per subslice, topology strides, and DSS grouping.
- `intel_sseu_ss_mask_t` stores either HSW per-slice masks or Xe_HP bitmap masks.
- `struct sseu_dev_info` stores available topology, EU masks, totals, power-gating capability flags, and maximum dimensions.
- `struct intel_sseu` stores requested context/engine power-gating configuration.
- Inline helpers include `intel_sseu_from_device_info()`, `intel_sseu_has_subslice()`, and `intel_sseu_find_first_xehp_dss()`.

## Control flow
The header provides inline topology checks and conversions. Non-inline control is implemented in `intel_sseu.c`: callers initialize GT topology, build RPCS values, copy masks to userspace, or print topology.

## Dependencies
It includes Linux types/kernel helpers and `i915_gem.h` for GEM assertions. It forward declares DRM/i915/GT/printer types and relies on bitmap helpers for Xe_HP DSS operations.

## Integration points
The structures are embedded in GT info, used by context setup for power-gating requests, by RPS for CHV frequency decisions, by UAPI topology query paths, by debugfs status/topology files, and by perf when pinning a stable SSEU configuration.

## Risks
The union mask layout requires callers to branch on `has_xehp_dss`. `intel_sseu_from_device_info()` is HSW-style and uses `subslice_mask.hsw[0]`, so it is not a generic Xe_HP conversion. Invalid `max_*` fields can cause wrong UAPI strides or out-of-bounds conceptual topology.

## Test/build signals
There are no local tests in the header. Consumers of topology init, debugfs, UAPI query, and context RPCS generation provide build coverage.
