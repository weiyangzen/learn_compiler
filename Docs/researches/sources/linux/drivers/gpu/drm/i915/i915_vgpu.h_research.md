# Research: sources/linux/drivers/gpu/drm/i915/i915_vgpu.h

## Purpose
`i915_vgpu.h` declares i915’s Intel GVT-g/vGPU detection, capability, registration, and ballooning interfaces.

## Important APIs/data structures
It forward-declares `struct drm_i915_private` and `struct i915_ggtt`, then declares `intel_vgpu_detect()`, `intel_vgpu_active()`, `intel_vgpu_register()`, capability checks for full PPGTT, HWSP emulation, huge GTT, and GGTT balloon/deballoon functions.

## Control flow
The header has no runtime logic. Driver initialization calls detection before normal MMIO setup, then later calls registration and GGTT ballooning when the relevant subsystems are ready.

## Dependencies
It includes Linux integer types and relies on implementation details from `i915_vgpu.c` and PV info headers indirectly.

## Integration points
Driver probe, GGTT setup/teardown, display readiness notification, and feature gating include this header.

## Risks
Call ordering matters: detection is designed for early use before normal uncore BAR mappings, while ballooning requires initialized GGTT state.

## Test/build signals
Compilation validates declarations. Runtime validation is through vGPU detection logs and successful balloon/deballoon behavior in virtualized environments.
