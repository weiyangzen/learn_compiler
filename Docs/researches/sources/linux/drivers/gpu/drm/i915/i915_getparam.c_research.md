# Research: sources/linux/drivers/gpu/drm/i915/i915_getparam.c

## Purpose
This file implements the legacy `I915_GETPARAM` ioctl. It reports device IDs, hardware capabilities, feature flags, engine presence, topology values, firmware/PXP status, scheduler/perf versions, and mmap behavior to userspace.

## Important APIs/Data Structures
- `i915_getparam_ioctl()` is the only exported function.
- Input/output is `drm_i915_getparam_t`, with `param->param` selecting the queried value and `param->value` receiving an `int`.
- It reads `drm_i915_private`, PCI device, display, root GT SSEU info, engine lookup, PXP/uC/perf helpers, and feature macros.

## Control Flow
The ioctl initializes `value` to zero and switches on the requested parameter. Obsolete UMS/DRI parameters are rejected with `-ENODEV`. Basic fields return PCI ID/revision, fence count, overlay availability, engine existence, LLC/WT/PPGTT/semaphore/security capabilities, parser version, SSEU totals, GPU reset support, HuC/PXP readiness, mmap versions, scheduler caps, and perf frequencies. Many modern GEM/execbuf capability bits are hard-coded true for supported hardware. Topology masks are rejected on Xe_HP and newer in favor of topology queries. Unknown parameters log a debug message and return `-EINVAL`. On success, the value is copied to userspace with `put_user()`.

## Dependencies
The file depends on display overlay availability, GEM mmap version, engine UABI lookup, PXP readiness, command parser version, perf version/timestamp helpers, GT SSEU topology, HuC status, scheduler caps, PCI core, and UAPI parameter constants.

## Integration Points
`i915_driver.c` routes `DRM_IOCTL_I915_GETPARAM` to this function with `DRM_RENDER_ALLOW`. Userspace drivers and compatibility layers query it during device discovery and feature negotiation.

## Risks
This is UABI-sensitive. Hard-coded true values document expected universal support across the driver's supported hardware; changing them can break userspace feature detection. Returning `-EINVAL` versus `-ENODEV` matters for compatibility. Some values depend on media GT selection or GuC submission mode, so platform checks must stay aligned with the rest of the driver.

## Test/Build Signals
Build coverage validates all referenced UAPI constants and helper symbols. Runtime validation includes userspace querying common params, old params receiving expected errors, HuC/PXP status propagation, topology rejection on Xe_HP+, and `put_user()` fault handling.
