# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_llc.h

## Purpose
This header exposes the LLC selftest verification hook to the rest of the i915 selftest code.

## Important APIs/data structures
- Forward declaration: `struct intel_llc`.
- Public function: `int st_llc_verify(struct intel_llc *llc);`.
- Include guard: `SELFTEST_LLC_H`.

## Control flow
The header has no runtime control flow. It allows callers that own an `intel_llc` instance to invoke the implementation in `selftest_llc.c`.

## Dependencies
- Depends only on the C declaration of `struct intel_llc`; it intentionally avoids including full LLC internals.

## Integration points
- Included by `selftest_llc.c` and any i915 selftest code that wants to call LLC table verification without depending on implementation details.

## Risks
- Signature changes must be kept synchronized with `selftest_llc.c`.
- The forward declaration hides type details, so callers must include appropriate LLC-owning headers elsewhere before constructing valid arguments.

## Test/build signals
- Build signal: consumers compile if the prototype matches the implementation and the include guard prevents duplicate declarations.
