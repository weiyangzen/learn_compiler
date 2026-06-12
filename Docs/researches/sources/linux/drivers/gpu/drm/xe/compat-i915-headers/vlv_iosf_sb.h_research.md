# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/vlv_iosf_sb.h

## Purpose
This compatibility header provides Valleyview IOSF sideband API stubs for Xe display builds.

## Important APIs/data structures
- `enum vlv_iosf_sb_unit` defines `BUNIT`, `PUNIT`, and `NCUNIT` identifiers.
- Inline stubs provide `vlv_iosf_sb_get()`, `vlv_iosf_sb_read()`, `vlv_iosf_sb_write()`, and `vlv_iosf_sb_put()`.
- The read stub returns `0`, the write stub returns `0`, and get/put are no-ops.

## Control flow
All functions are inline stubs with fixed behavior. No sideband port is acquired, read, written, or released.

## Dependencies
It includes `<linux/types.h>` and `vlv_iosf_sb_reg.h`, and forward-declares `struct drm_device`.

## Integration points
Shared display code with older i915 IOSF references can compile inside Xe even when Xe hardware paths do not use Valleyview sideband access.

## Risks
These stubs silently ignore writes and return zero for reads. They are only safe for code paths that are unreachable or irrelevant for Xe-supported platforms; otherwise they can mask missing hardware implementation.

## Test/build signals
The build signal is successful compilation of shared display code with IOSF references. Runtime signal should be absence of executed IOSF-dependent behavior on Xe platforms.
