# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_errno_codes.h

## Purpose
This header publishes a minimal sanitizer-owned set of errno numeric constants so sensitive runtime code can reason about common failures without including `<errno.h>`.

## Important APIs/Data Structures
- Macro constants: `errno_ENOMEM`, `errno_EBUSY`, `errno_EINVAL`, `errno_ERANGE`, `errno_ENAMETOOLONG`, `errno_ENOSYS`
- `extern const int errno_EOWNERDEAD` for the one value that may be absent or numerically different

## Control Flow
All behavior is in preprocessor branches:
- choose Haiku-specific errno encodings when `__HAIKU__` is set
- otherwise use the conventional Unix numeric assignments
- declare `errno_EOWNERDEAD` for out-of-line definition

## Dependencies
This file is self-contained except for the matching definition supplied by `sanitizer_errno.cpp`.

## Integration Points
Included by `sanitizer_errno.h` and directly by code that only needs stable errno numbers. It forms the numeric side of the errno abstraction, while `sanitizer_errno.cpp` validates those numbers against libc.

## Risks
- Hard-coded numbers are a maintenance hazard on unusual platforms.
- Only a narrow errno subset is represented; callers still need direct libc headers for less common codes.

## Test/Build Signals
- Build signal is indirect: `sanitizer_errno.cpp` statically checks several of these macros against real libc values.
- Platform specialization for Haiku shows this header is part of the portability surface, not just documentation.
