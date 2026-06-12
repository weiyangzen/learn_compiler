# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_errno.h

## Purpose
`sanitizer_errno.h` provides a sanitizer-local `errno` access shim. Its goal is to let runtime code read and write thread-local errno without including `<errno.h>` in files that must avoid system headers.

## Important APIs/Data Structures
The header declares `extern "C" int *__errno_location();` and defines `errno` as `(*__errno_location())`. It remaps `__errno_location` to platform-specific C library entry points such as `__error`, `__errno`, `___errno`, `_errno`, `_errnop`, and `_Errno`.

## Control Flow
All behavior is compile-time macro selection based on `SANITIZER_*` platform flags. At runtime, `errno` expansion calls the selected platform function and dereferences the returned pointer.

## Dependencies
The header includes `sanitizer_errno_codes.h` for common errno constants and `sanitizer_platform.h` for platform selection macros. It intentionally does not include `<errno.h>`.

## Integration Points
Sanitizer runtime and interceptor code can include this header to use `errno` while preserving the no-system-header boundary. It pairs with `sanitizer_errno.cpp`, which is allowed to include `<errno.h>` and validate constants.

## Risks
The platform alias must match the target libc ABI. An incorrect alias would silently redirect errno to the wrong function or fail to link. Defining a macro named `errno` also requires careful include ordering to avoid conflicts with external headers.

## Test/Build Signals
Build success on each supported platform validates symbol naming and declaration compatibility. Runtime tests that trigger failed syscalls through sanitizer wrappers should verify that errno is visible to intercepted code.
