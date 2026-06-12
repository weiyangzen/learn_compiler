# Research: sources/linux/drivers/gpu/drm/i915/intel_gvt.h

## Purpose
This header defines the i915-facing GVT contract, including lifecycle wrappers, MMIO table iteration, and the operation callbacks supplied by the GVT implementation when virtualization support is enabled.

## Important APIs/Data Structures
- `struct intel_gvt_mmio_table_iter` carries the i915 device, caller data, and an MMIO handling callback.
- Public lifecycle declarations: `intel_gvt_init()`, `intel_gvt_driver_remove()`, `intel_gvt_resume()`, and `intel_gvt_init_host()`.
- `intel_gvt_iterate_mmio_table()` exposes register-table iteration.
- `struct intel_vgpu_ops` contains `init_device`, `clean_device`, and `pm_resume` callbacks.
- `intel_gvt_set_ops()` and `intel_gvt_clear_ops()` register or unregister callback providers.
- Stub implementations are provided when `CONFIG_DRM_I915_GVT` is disabled.

## Control Flow
With GVT enabled, i915 calls the lifecycle functions and a GVT provider registers callbacks through `set_ops`. With GVT disabled, lifecycle calls compile to no-ops and MMIO iteration returns success without doing work.

## Dependencies
- `CONFIG_DRM_I915_GVT` controls the full versus stub API.
- `linux/types.h` provides integer and bool-related types.
- `struct drm_i915_private` is forward-declared to avoid pulling in the full driver private header.

## Integration Points
- Included by i915 driver lifecycle code and `intel_gvt_mmio_table.c`.
- External GVT modules consume the callback registration API.
- MMIO snapshot code passes a callback through `intel_gvt_mmio_table_iter`.

## Risks
- Stubbed success when GVT is disabled is intentional but can hide missing virtualization behavior in builds where it was expected.
- Callback ownership is external, so registration and clearing must match exactly.
- Empty iterator struct in disabled builds limits accidental use but also means code must remain inside proper config guards when accessing fields.

## Test/Build Signals
- Conditional compilation verifies both GVT-enabled and disabled driver builds.
- Header stubs keep non-GVT builds free of linker dependencies on the implementation file.
