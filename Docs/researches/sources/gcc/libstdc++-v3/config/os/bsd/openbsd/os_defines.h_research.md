# Research: sources/gcc/libstdc++-v3/config/os/bsd/openbsd/os_defines.h

## Purpose
Defines OpenBSD-wide dynamic C99 feature-availability macros for libstdc++.

## Important APIs/Data Structures
- Sets `_GLIBCXX_USE_C99_DYNAMIC`, `_GLIBCXX_USE_C99_LONG_LONG_DYNAMIC`, `_GLIBCXX_USE_C99_FLOAT_TRANSCENDENTALS_DYNAMIC`, and `_GLIBCXX_USE_C99_FP_MACROS_DYNAMIC` from `__ISO_C_VISIBLE >= 1999`.

## Control Flow
- No runtime logic.

## Dependencies
- Depends on OpenBSD feature-visibility macros.

## Integration Points
- Affects C99-dependent facilities across the library, not just locales.

## Risks
- One shared predicate drives several feature flags, so a bad assumption propagates widely.

## Test/Build Signals
- Compile coverage under multiple visibility settings is the key verification signal.
