# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_errno.cpp

## Purpose
This translation unit binds sanitizer-private errno constants to the host libc values without forcing sensitive runtime code to include `<errno.h>`. It also supplies the one non-macro errno value, `errno_EOWNERDEAD`, behind a portability fallback.

## Important APIs/Data Structures
- `COMPILER_CHECK(errno_ENOMEM == ENOMEM)` and similar checks validate that the constants exposed in `sanitizer_errno_codes.h` still match the platform headers.
- `extern const int errno_EOWNERDEAD` is defined here because its presence is platform-dependent.

## Control Flow
There is no runtime control flow. The file is almost entirely compile-time validation:
- include private errno codes and internal definitions
- include `<errno.h>`
- run `static_assert`-style checks for common errno values
- define `errno_EOWNERDEAD` either to `EOWNERDEAD` or `-1`

## Dependencies
- `sanitizer_errno_codes.h` for the sanitizer-side numeric constants
- `sanitizer_internal_defs.h` for `COMPILER_CHECK`
- `<errno.h>` for the canonical platform values

## Integration Points
Headers such as `sanitizer_errno.h` let interceptors use errno-related logic without directly depending on system headers. This file is the one place that validates the abstraction against libc.

## Risks
- If a platform changes one of the assumed errno numbers, build breaks immediately.
- `errno_EOWNERDEAD == -1` is a sentinel; consumers must treat it as "unsupported", not as a real errno.

## Test/Build Signals
- Strong compile-time signal: four `COMPILER_CHECK` assertions fail the build on mismatch.
- Portability signal: `#if defined(EOWNERDEAD)` guards older targets that lack the macro entirely.
