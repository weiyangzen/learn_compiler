# Research: sources/linux/drivers/gpu/drm/i915/i915_dpt.h

## Purpose
`i915_dpt.h` declares the public i915 Display Page Table helpers and the display DPT interface object.

## Important APIs/Data Structures
- Forward-declares `struct i915_address_space`, `struct i915_vma`, and `struct intel_dpt`.
- Declares `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, and `i915_dpt_offset()`.
- Declares `extern const struct intel_display_dpt_interface i915_display_dpt_interface`.

## Control Flow
The header exposes the intended lifecycle: create a DPT through the display interface, convert to VM for binding, pin the DPT backing object into GGTT, query its offset, unpin it, and destroy through the interface.

## Dependencies
- Includes `<linux/types.h>` for `u64` and integer types.
- Depends conceptually on the display parent-interface definition for the extern interface type.
- Implementation lives in `i915_dpt.c`.

## Integration Points
- Used by display code that needs to own a DPT while still calling into i915 for VM/GGTT mechanics.
- Used by code paths that need the GGTT offset of a pinned DPT VMA.

## Risks
- Callers must balance pin/unpin and keep the `intel_dpt` alive while using the returned VM or VMA.
- The interface declaration must match the implementation and display parent-interface type.

## Test/Build Signals
- Build/link success verifies symbol declarations.
- Runtime behavior is validated through DPT creation, binding, pinning, suspend/resume, and destroy tests.
