# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_getauxval.h

## Purpose
This header centralizes feature detection and compatibility handling for `getauxval()`, which is not uniformly available across libc versions and operating systems.

## Important APIs/Data Structures
- `SANITIZER_USE_GETAUXVAL` feature macro
- Weak declaration `extern "C" SANITIZER_WEAK_ATTRIBUTE unsigned long getauxval(unsigned long type);`
- NetBSD inline compatibility implementation that walks `AuxInfo` entries from `_dlauxinfo()`

## Control Flow
- On Linux/Fuchsia, preprocessor logic decides whether the platform has a direct `<sys/auxv.h>` declaration or only a weak runtime lookup
- On NetBSD, `getauxval` is implemented inline by scanning the auxiliary vector until `AT_NULL`

## Dependencies
- `sanitizer_platform.h` and `sanitizer_glibc_version.h`
- On NetBSD: `<dlfcn.h>` and `<elf.h>`
- On native-support Linux/Fuchsia: `<sys/auxv.h>`

## Integration Points
Sanitizer code that needs aux vector entries can include this header and then use `getauxval` uniformly across libc variants. It avoids scattering glibc version logic through the runtime.

## Risks
- Weak-symbol use means callers still need to handle the possibility that the function is absent at runtime.
- The NetBSD path depends on `_dlauxinfo()` and `AuxInfo` layout remaining stable.

## Test/Build Signals
- Build signal is largely preprocessor-based: support flips on glibc version, Android API level, Fuchsia, or NetBSD.
- The compatibility path is deliberately header-only, which keeps linkage simple but makes correctness sensitive to platform headers.
