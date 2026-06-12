# Research: sources/gcc/libstdc++-v3/config/os/aix/os_defines.h

## Purpose
Injects AIX-wide feature and ABI macros before other libstdc++ headers are parsed.

## Important APIs/Data Structures
- Defines `_LARGE_FILE_API`, `_ALL_SOURCE`, `__COMPATMATH__`, `__LIBC_NO_CPP_MATH_OVERLOADS__`, and `_GLIBCXX_USE_WEAK_REF 0`.

## Control Flow
- No runtime logic; inclusion changes compilation policy and system-header visibility.

## Dependencies
- Depends on AIX headers honoring these feature-test macros.

## Integration Points
- Affects more than locale code, including large-file APIs, math declarations, and weak-symbol behavior.

## Risks
- Feature macros that are missing or late can create declaration mismatches or ABI issues.

## Test/Build Signals
- Build verification should include AIX-specific header, math, and thread coverage.
