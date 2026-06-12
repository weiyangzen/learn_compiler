# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_errno.cpp

## Purpose
`sanitizer_errno.cpp` anchors sanitizer-private errno constants against the platform `<errno.h>` values without forcing sensitive runtime files, especially interceptors, to include system errno headers. It gives the common runtime a translation layer between hard-coded sanitizer errno code macros and the actual target C library values.

## Important APIs/Data Structures
The file defines `__sanitizer::errno_EOWNERDEAD` as an exported `const int` whose value is either `EOWNERDEAD` or `-1` when the platform lacks that errno. It also compile-time checks `errno_ENOMEM`, `errno_EBUSY`, `errno_EINVAL`, and `errno_ERANGE` against the system constants.

## Control Flow
There is no runtime control flow except the conditional compilation around `EOWNERDEAD`. Static assertions run at compile time through `COMPILER_CHECK`; mismatches fail the build before runtime libraries can be produced.

## Dependencies
The file depends on `sanitizer_errno_codes.h` for sanitizer errno macros and `sanitizer_internal_defs.h` for `COMPILER_CHECK`. It intentionally includes `<errno.h>` here, centralizing that dependency in a small source file.

## Integration Points
Headers and interceptors can include `sanitizer_errno_codes.h` or `sanitizer_errno.h` and avoid `<errno.h>`. The `errno_EOWNERDEAD` symbol is declared in the header and defined here, so users get a platform-aware value.

## Risks
The hard-coded errno macros must stay aligned with supported platforms. If a platform differs from the assumed values and is not covered by conditional definitions, `COMPILER_CHECK` intentionally breaks the build. `EOWNERDEAD == -1` is a sentinel that consumers must treat as "not available".

## Test/Build Signals
Successful compilation is the main signal: the static assertions validate core errno values. Platform builds without `EOWNERDEAD` should still link because the fallback definition is provided.
