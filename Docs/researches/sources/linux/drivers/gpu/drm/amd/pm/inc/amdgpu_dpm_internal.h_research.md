# Research: sources/linux/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm_internal.h

## Purpose

`amdgpu_dpm_internal.h` is a small internal PM header that exposes one shared helper, `amdgpu_dpm_get_display_cfg`, to DPM implementation files. Its role is to let legacy PowerPlay/DPM code refresh the AMDGPU display power-management configuration without making that helper part of the wider public PM API surface.

## Important APIs And Data Structures

The only API declared here is:

`void amdgpu_dpm_get_display_cfg(struct amdgpu_device *adev);`

The only data structure referenced is `struct amdgpu_device`, through the pointer argument. The declaration implies that implementation state is stored on or reachable from `adev`, such as PM display configuration fields, but this header does not define those fields.

## Control Flow

The header has no executable control flow. It provides a prototype that allows DPM code to call a common display-configuration collection routine. Callers are expected to have a valid `struct amdgpu_device` and to call this at points where display state affects PM policy or clocks.

## Dependencies

This header depends on a visible declaration of `struct amdgpu_device` from surrounding include order. It uses only an include guard and does not include other headers itself.

## Integration Points

The integration point is between DPM implementations and display-aware PM state. Within the listed source subset, the declaration is relevant to the PM/DPM boundary and keeps this display-configuration helper separate from the larger public API declared in `amdgpu_dpm.h`.

## Risks

Because the header is minimal, the main risk is include-order fragility: users need `struct amdgpu_device` declared before this prototype is compiled. Another risk is accidental promotion of internal helpers into the public `amdgpu_dpm.h` surface, which would increase coupling.

Changing the function signature requires synchronized changes in its implementation and all internal DPM callers. Since this helper likely updates display-dependent PM decisions, stale or missed calls can produce incorrect clock or power behavior after display topology changes.

## Test And Build Signals

Build signals are straightforward: missing `struct amdgpu_device` declarations, prototype mismatches with the implementation, or unresolved references from DPM files. Runtime validation should focus on display configuration changes that require PM clock recalculation, especially hotplug, mode changes, suspend/resume, and legacy DPM paths.
