# Research: sources/gcc/libquadmath/quadmath_weak.h

## Purpose
Defines weak-reference aliases for libquadmath entry points so optional call sites can probe symbol availability without forcing strong linkage.

## Important APIs/data structures
- Macro machinery:
  - `__qmath2`
  - `__qmath3`
  - `__qmath_(name)`
- Declares weak references for nearly all public libquadmath real, complex, and conversion functions, including `strtoflt128` and `quadmath_snprintf`.

## Control flow
- No runtime logic beyond linker behavior.
- When `SUPPORTS_WEAK` is set, `__qmath_foo` becomes a weak reference to `foo`; otherwise the macros collapse to ordinary names/no-ops.

## Dependencies
- `quadmath.h`
- Toolchain support for `__attribute__((__weakref__))`

## Integration points
- Intended for internal or adjacent GCC runtime components that want to opportunistically call libquadmath functions.
- Mirrors the public declarations in `quadmath.h`, so additions to the public API need parallel updates here.

## Risks
- Weak-reference support is platform/toolchain dependent.
- Missing updates for new public APIs lead to asymmetric optional-link behavior that is easy to overlook.

## Test/build signals
- Build-time feature macro `SUPPORTS_WEAK` controls semantics.
- Link-time tests are the meaningful validation, not unit tests.
