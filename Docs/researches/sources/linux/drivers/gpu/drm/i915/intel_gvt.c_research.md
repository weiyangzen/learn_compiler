# Research: sources/linux/drivers/gpu/drm/i915/intel_gvt.c

## Purpose
This file provides i915 host-side integration for Intel GVT-g virtualization. It tracks i915 devices eligible for GVT, snapshots initial PCI/MMIO state for virtualization, registers or unregisters external GVT operations, and exports selected i915 symbols to the GVT module namespace.

## Important APIs/Data Structures
- Globals: `intel_gvt_devices`, `intel_gvt_ops`, and `intel_gvt_mutex`.
- Device filtering: `is_supported_device()`.
- Initial-state helpers: `save_initial_hw_state()`, `free_initial_hw_state()`, `save_mmio()`, `handle_mmio()`.
- Device lifecycle: `intel_gvt_init_device()`, `intel_gvt_clean_device()`, `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`.
- Module handoff: `intel_gvt_set_ops()` and `intel_gvt_clear_ops()`.
- Symbol exports expose GEM, VM, request, context, runtime-PM, uncore, shmem, and fence helpers under `I915_GVT`.

## Control Flow
i915 devices call `intel_gvt_init()` and are added to a global list. When GVT operations are registered, all listed devices are initialized if enabled, host-side, supported, and not using unsupported GuC submission. Initialization snapshots PCI config space and a 2 MiB MMIO image using the GVT MMIO table, then calls the external `init_device` callback. Removal and ops clearing call the external cleanup callback and free snapshots under the same mutex. Resume delegates to `pm_resume` when a GVT device is active.

## Dependencies
- `intel_gvt.h` for operation contracts and MMIO iterator type.
- `i915_vgpu` state embedded in `drm_i915_private`.
- PCI config access, vmalloc/kzalloc memory management, and uncore MMIO reads.
- GVT MMIO table iteration from `intel_gvt_mmio_table.c`.
- GEM, GT context/ring, request, runtime-PM, and shmem helpers exported for GVT.

## Integration Points
- External GVT implementation modules register `struct intel_vgpu_ops` through exported namespace symbols.
- Driver load/unload and resume paths call the public GVT lifecycle wrappers.
- Initial hardware snapshots feed virtual GPU state construction and MMIO tracking.
- Kernel parameters, guest detection, supported platform checks, and GuC submission state gate virtualization availability.

## Risks
- Global ops/list state requires strict `intel_gvt_mutex` coverage to avoid registration/removal races.
- Initial MMIO snapshot size and table coverage must match the registers GVT expects to virtualize.
- Failure paths must free both PCI config and MMIO snapshots to avoid leaks.
- Symbol exports widen coupling between GVT and internal i915 implementation details.

## Test/Build Signals
- Compile-time `CONFIG_DRM_I915_GVT` controls whether this implementation and exports exist.
- Runtime logs report disabled GVT due to parameters, guest mode, unsupported hardware, GuC submission, or snapshot failure.
- `WARN_ON` in MMIO handling catches unaligned table entries.
