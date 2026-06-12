# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_utils.c

## Purpose
`intel_display_utils.c` implements small environment-detection helpers used by display code. It determines whether the driver is running as a guest and whether VT-d/IOMMU protection should be considered active for display purposes.

## Important APIs/data structures
The exported functions are `intel_display_run_as_guest()` and `intel_display_vtd_active()`. Both take `struct intel_display *`. `intel_display_vtd_active()` uses `display->drm->dev` to query IOMMU mapping.

## Control flow
`intel_display_run_as_guest()` is conditional on `CONFIG_X86`. On x86, it returns true when `hypervisor_is_type(X86_HYPER_NATIVE)` is false. On non-x86 builds it returns false because the helper is not supported there yet. `intel_display_vtd_active()` first checks `device_iommu_mapped(display->drm->dev)` and returns true if the device is IOMMU-mapped. Otherwise, it treats guest execution as implying host-enforced VT-d behavior.

## Dependencies
The file depends on Linux device APIs, DRM device structure, optional x86 hypervisor detection, and `intel_display_core.h`. Non-x86 builds compile without including x86 hypervisor headers.

## Integration points
Display code can use these helpers when choosing memory access or guard behavior sensitive to virtualization or IOMMU presence. The corresponding header also defines utility macros used by other display files, such as `fetch_and_zero()` in reset recovery.

## Risks
Guest detection is x86-specific and conservative. Treating all guests as VT-d active may be intentionally cautious but can over-approximate host behavior. Non-x86 guests currently return false for guest detection, which may miss virtualization-specific handling on those architectures.

## Test/build signals
Build signals include successful compilation with and without `CONFIG_X86`. Runtime signals include correct behavior on bare metal, x86 guests, and IOMMU-enabled systems. Paths depending on VT-d should be checked in virtualization and passthrough configurations.
