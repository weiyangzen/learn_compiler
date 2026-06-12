# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_stolen.h

## Purpose
This header declares the stolen-memory GEM region/object interface and exports the display-facing stolen-memory operations table.

## Important APIs/Data Structures
It declares `i915_gem_stolen_smem_setup()`, `i915_gem_stolen_lmem_setup()`, `i915_gem_object_create_stolen()`, `i915_gem_object_is_stolen()`, and the external `i915_display_stolen_interface`. It defines `I915_GEM_STOLEN_BIAS` as `SZ_128K`.

## Control Flow
There is no executable control flow. The declarations separate stolen-memory setup and object creation from users in memory-region and display code.

## Dependencies
The header includes Linux types and forward-declares `drm_i915_private`, `drm_i915_gem_object`, and `intel_memory_region`. It also depends on the display stolen interface type being visible to compilation units that include it.

## Integration Points
Memory-region discovery/setup code calls the setup functions. GEM code can request stolen objects through the object factory. Display code consumes `i915_display_stolen_interface` for stolen node management.

## Risks
The stolen bias is part of allocation policy and must remain consistent with implementation assumptions. Header misuse can expose stolen object creation on platforms where setup returned no usable stolen region, so callers must handle errors.

## Test/Build Signals
Compilation of stolen setup users and display stolen-memory users validates this header. Runtime object creation through the declared API validates that the corresponding region was initialized.
