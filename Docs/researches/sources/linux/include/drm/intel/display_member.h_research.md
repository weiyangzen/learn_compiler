# Research: sources/linux/include/drm/intel/display_member.h

## Purpose
Provides a compile-time layout contract that lets shared Intel display code derive an `intel_display` pointer relative to an embedded `drm_device` without knowing whether the parent object is i915 or xe.

## Important APIs/Data Structures
`struct __intel_generic_device` models the required relative placement of `struct drm_device drm` and `struct intel_display *display`. `INTEL_DISPLAY_MEMBER_STATIC_ASSERT(type, drm_member, display_member)` verifies that a concrete parent structure keeps the same relative offsets.

## Control Flow
There is no runtime flow. Parent driver structures use the macro during compilation; if offsets diverge, `static_assert` fails before code relying on generic offset arithmetic can build.

## Dependencies
Depends on `build_bug`, `offsetof`, `__stringify`, and `struct drm_device`; forward-declares `struct intel_display`.

## Integration Points
The header is an integration shim for display code shared by i915 and xe. It avoids including full private device definitions while still enforcing a common layout requirement.

## Risks
The contract is brittle by design: moving either parent structure member without updating shared conversion logic will fail compilation. If a caller omits the static assertion, runtime pointer derivation could become unsafe.

## Test/Build Signals
The primary signal is a compile-time static assertion. No standalone runtime test exists; coverage comes from building parent drivers that include the assertion.
