# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dvo.h

## Purpose
`intel_dvo.h` declares DVO initialization while allowing non-I915 builds to compile without DVO support.

## Important APIs/data structures
The header forward-declares `struct intel_display`. When `I915` is defined it declares `intel_dvo_init(struct intel_display *display)`. Otherwise it provides an empty static inline stub.

## Control flow
Display initialization can call `intel_dvo_init()` unconditionally from code that includes this header. In builds without I915 support the call compiles away.

## Dependencies
The header has no includes and relies only on a forward declaration.

## Integration points
This is the public entry point for `intel_dvo.c` into broader display device setup. The conditional stub isolates build configurations that do not include the i915 DVO implementation.

## Risks
The stub means missing DVO support in non-I915 builds is silent by design. Callers should not assume a connector is created after calling the function.

## Test/build signals
Build variants with and without `I915` should compile. Runtime validation is DVO connector creation and bridge probing only in I915-enabled builds.
