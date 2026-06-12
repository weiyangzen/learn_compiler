# Research: sources/gcc/libstdc++-v3/config/os/bsd/dragonfly/os_defines.h

## Purpose
Configures DragonFly-wide C99 feature availability checks for libstdc++.

## Important APIs/Data Structures
- Defines `_GLIBCXX_USE_C99*` flags, `_GLIBCXX_USE_C99_DYNAMIC`, and long-long dynamic checks derived from `__LONG_LONG_SUPPORTED` and C visibility.

## Control Flow
- No runtime logic.

## Dependencies
- Depends on `<sys/cdefs.h>` and DragonFly feature-visibility macros.

## Integration Points
- Affects C99 availability assumptions across the library, not just locale code.

## Risks
- Feature-detection drift can hide or expose interfaces incorrectly.

## Test/Build Signals
- Compile coverage across multiple header-visibility settings is the main verification signal.
