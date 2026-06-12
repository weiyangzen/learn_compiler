# Research: sources/linux/drivers/gpu/drm/i915/i915_vgpu.c

## Purpose
`i915_vgpu.c` implements Intel GVT-g guest detection and vGPU-specific graphics memory ballooning. It lets an i915 guest reserve host-owned portions of GGTT address space so command addresses can remain in the guest’s view without hypervisor address translation.

## Important APIs/data structures
Public functions include `intel_vgpu_detect()`, `intel_vgpu_register()`, `intel_vgpu_active()`, `intel_vgpu_has_full_ppgtt()`, `intel_vgpu_has_hwsp_emulation()`, `intel_vgpu_has_huge_gtt()`, `intel_vgt_balloon()`, and `intel_vgt_deballoon()`. Internal state uses `struct _balloon_info_` with four `drm_mm_node` ranges for mappable and unmappable excluded regions.

## Control flow
Detection maps the PV info MMIO page directly from PCI BAR 0, checks magic/version, reads caps, marks vGPU active, and initializes a lock. Registration writes display-ready to the PV interface. Ballooning reads available mappable/unmappable ranges from PV registers, validates them against GGTT limits, reserves the gaps before and after each available range, and unwinds prior reservations on failure. Deballooning removes any allocated reservation nodes and reduces reserved accounting.

## Dependencies
It depends on DRM print, PCI MMIO mapping, `i915_pvinfo.h`, GGTT reservation APIs, uncore reads/writes, and `i915_drv.h`.

## Integration points
Driver init detects vGPU, GGTT setup calls balloon/deballoon, display init notifies readiness, and feature checks alter PPGTT/HWSP/GTT behavior.

## Risks
Invalid PV configuration can reserve wrong address ranges; the code validates ordering against mappable and total GGTT bounds. Balloon info is static global state, so lifecycle assumptions are single-device oriented.

## Test/build signals
Runtime logs show detection, configuration, balloon success/failure, and deballoon ranges. Build checks PV struct size against `VGT_PVINFO_SIZE`.
