# Research: sources/linux/drivers/gpu/drm/i915/i915_gtt_view_types.h

## Purpose
This header defines compact type descriptions for alternate GTT views of GEM objects, such as rotated, partial, and remapped views. These views let display and VMA code bind object memory with a layout different from the object's normal linear layout.

## Important APIs/Data Structures
- `struct intel_remapped_plane_info` describes one plane in GTT pages, with offset, linear flag, and either width/height/source stride/destination stride or linear size.
- `struct intel_rotation_info` stores two remapped planes for rotated views.
- `struct intel_partial_info` stores byte offset and size for partial views.
- `struct intel_remapped_info` stores up to four remapped planes plus plane alignment.
- `enum i915_gtt_view_type` encodes normal and alternate view types; non-normal enum values equal the size of their corresponding payload structure.
- `struct i915_gtt_view` stores the type and a union of payloads.

## Control Flow
There is no runtime control flow. The type value determines which union member is valid. Packed layout and comments emphasize that members must not contain holes/padding because view identity can be compared or hashed by raw structure content elsewhere.

## Dependencies
It includes Linux integer types only.

## Integration Points
Display plane code, framebuffer rotation/remapping logic, and VMA instance lookup use these structures to request a specific GTT binding view. `i915_gem_object_ggtt_pin()` and VMA instance code receive `const struct i915_gtt_view *`.

## Risks
Changing structure layout, packing, enum values, or padding can break VMA cache keys and view equality. The bitfield layout in `intel_remapped_plane_info` must remain compatible with assumptions about page units and linear/nonlinear interpretation.

## Test/Build Signals
Compile coverage catches type users. Runtime validation includes rotated framebuffer scanout, partial bindings, remapped multi-plane formats, and VMA reuse for identical views.
