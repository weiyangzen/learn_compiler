# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_errno.h

## Purpose
This header exposes errno access to sanitizer runtime code without pulling system headers into interceptor-heavy files. It standardizes how the runtime locates the thread-local errno object across supported platforms.

## Important APIs/Data Structures
- Platform remapping macros map `__errno_location` to libc-specific symbols such as `__error`, `__errno`, `_errno`, or `_errnop`.
- `extern "C" int *__errno_location();` declares the resolved accessor.
- `#define errno (*__errno_location())` gives sanitizer code a libc-like `errno` expression.

## Control Flow
The file is preprocessor-driven:
- include shared errno codes and platform macros
- choose the correct underlying errno accessor name per OS
- declare the accessor
- redefine `errno` as an lvalue through that accessor

## Dependencies
- `sanitizer_errno_codes.h` for private errno values used alongside `errno`
- `sanitizer_platform.h` for OS feature macros

## Integration Points
Any runtime code that cannot safely include `<errno.h>` can include this header and still read or write errno. It is especially relevant to interceptors and low-level support code that must avoid extra libc header exposure.

## Risks
- Unsupported platforms need their own `__errno_location` mapping or this abstraction breaks.
- Because `errno` is macro-redefined, accidental clashes with system headers can be confusing if include order is wrong.

## Test/Build Signals
- Build-time signal comes from platform selection: missing macro coverage will surface as unresolved symbols.
- The header is intentionally thin, so correctness depends on successful linkage with the target libc's errno accessor.
