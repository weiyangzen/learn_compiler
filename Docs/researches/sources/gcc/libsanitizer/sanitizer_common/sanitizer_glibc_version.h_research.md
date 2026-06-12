# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_glibc_version.h

## Purpose
This header normalizes glibc-version feature probing for sanitizer code that needs `__GLIBC_PREREQ` without assuming the macro is always available.

## Important APIs/Data Structures
- Inclusion of `<features.h>` on Linux and Fuchsia
- Fallback definition `#define __GLIBC_PREREQ(x, y) 0`

## Control Flow
There is no runtime behavior. The header:
- conditionally includes glibc feature definitions
- guarantees that `__GLIBC_PREREQ` exists afterward, even on non-glibc builds

## Dependencies
- `sanitizer_platform.h`
- Optionally `<features.h>`

## Integration Points
Used by `sanitizer_getauxval.h` and any other compatibility code that needs to branch on glibc version while still compiling on non-glibc environments.

## Risks
- The fallback macro silently reports "not new enough", so build behavior depends on callers treating that as the conservative path.

## Test/Build Signals
- This file is purely a build-time compatibility shim.
- The presence of the fallback macro is a strong signal that sanitizer common code is expected to compile across mixed libc environments.
