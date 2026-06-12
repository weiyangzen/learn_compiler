# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_errno_codes.h

## Purpose
`sanitizer_errno_codes.h` exposes a small set of errno numeric constants without including system errno headers. It is the low-level constant source used by sanitizer code that must stay independent of libc headers.

## Important APIs/Data Structures
The header defines macros for `errno_ENOMEM`, `errno_EBUSY`, `errno_EINVAL`, `errno_ERANGE`, `errno_ENAMETOOLONG`, and `errno_ENOSYS`. Haiku receives different numeric values. `errno_EOWNERDEAD` is declared as an external `const int` because availability and value differ by platform.

## Control Flow
There is no runtime control flow. Preprocessor selection chooses the Haiku values or the default values at compile time.

## Dependencies
The header has no local includes. It only opens the `__sanitizer` namespace and declares one external constant, leaving validation and definition to `sanitizer_errno.cpp`.

## Integration Points
This file is included by `sanitizer_errno.h` and `sanitizer_errno.cpp`. It can also be used by interceptors or low-level wrappers that need errno values while avoiding `<errno.h>`.

## Risks
The numeric constants are intentionally duplicated from platform ABIs, which makes drift the central risk. Haiku-specific values show that not all platforms follow POSIX-like numbering. `errno_EOWNERDEAD` requires a definition to avoid link failures.

## Test/Build Signals
The companion source file compile-time checks several constants against `<errno.h>`. Cross-platform builds are the key signal, especially Haiku and older platforms lacking `EOWNERDEAD`.
