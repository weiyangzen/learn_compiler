# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_glibc_version.h

## Purpose
`sanitizer_glibc_version.h` provides a safe `__GLIBC_PREREQ` availability layer for sanitizer code. It lets other headers test glibc versions even when building on non-glibc platforms.

## Important APIs/Data Structures
The only significant interface is the `__GLIBC_PREREQ(x, y)` macro. On Linux or Fuchsia it includes `<features.h>` when available; if the macro is still missing, it defines it as `0`.

## Control Flow
There is no runtime control flow. The preprocessor selects whether to include libc feature definitions and supplies a fallback macro.

## Dependencies
The header includes `sanitizer_platform.h` and conditionally depends on `<features.h>`.

## Integration Points
`sanitizer_getauxval.h` uses this header to decide whether glibc has `getauxval`. Other platform-conditional sanitizer code can safely use `__GLIBC_PREREQ` after including this file.

## Risks
The fallback value of `0` is conservative but can disable features unless another platform branch enables them. Including `<features.h>` is intentionally limited to relevant platforms to avoid portability issues.

## Test/Build Signals
Compilation on glibc, non-glibc Linux, Fuchsia, and non-Linux platforms validates that `__GLIBC_PREREQ` is always defined and does not introduce unwanted system-header dependencies.
