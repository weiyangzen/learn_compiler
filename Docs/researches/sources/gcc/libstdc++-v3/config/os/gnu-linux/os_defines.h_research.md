# Research: sources/gcc/libstdc++-v3/config/os/gnu-linux/os_defines.h

## Purpose
Applies GNU/Linux-wide configuration macros for glibc quirks, feature detection, and threading behavior.

## Important APIs/Data Structures
- Defines `__NO_CTYPE`, `_GLIBCXX_NO_OBSOLETE_ISINF_ISNAN_DYNAMIC`, optional `_GLIBCXX_HAVE_FLOAT128_MATH`, `_GLIBCXX_MAY_HAVE___CXA_THREAD_ATEXIT_IMPL`, `_GLIBCXX_NATIVE_THREAD_ID`, and glibc-version-gated threading adjustments.
- It also conditionally undefines `_GLIBCXX_HAVE_GETS` for newer glibc with `_GNU_SOURCE`.

## Control Flow
- No runtime logic; decisions are driven by glibc version and architecture macros.

## Dependencies
- Depends on `<features.h>`, `__GLIBC_PREREQ`, Linux threading behavior, and architecture feature macros.

## Integration Points
- Affects math, C header compatibility, thread ID semantics, and thread-exit support across the whole library.

## Risks
- Version-sensitive glibc logic is easy to bit-rot.

## Test/Build Signals
- Build verification should cover multiple glibc versions and architectures, not just locale code.
