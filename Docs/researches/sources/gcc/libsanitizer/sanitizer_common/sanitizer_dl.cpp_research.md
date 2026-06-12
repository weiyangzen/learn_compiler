# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_dl.cpp

## Purpose
This file implements a tiny libc-dependent helper that identifies the shared object containing the sanitizer runtime itself, or the main program in static-link cases where that symbol lives there.

## Important APIs/Data Structures
The only concrete API is `DladdrSelfFName()`, which uses the global `SanitizerToolName` symbol as the probe address and reads `Dl_info::dli_fname` on glibc.

## Control Flow
On glibc builds, the function calls `dladdr` on the address of `SanitizerToolName` and returns `info.dli_fname` if lookup succeeds. On non-glibc builds, or on lookup failure, it simply returns `nullptr`.

## Dependencies
It depends on the declaration in `sanitizer_dl.h`, `sanitizer_platform.h` for `SANITIZER_GLIBC`, and `<dlfcn.h>` on glibc targets.

## Integration Points
Other sanitizer-common code can call this helper when it needs the owning DSO path for reporting, locating adjacent resources, or distinguishing shared and static runtime layouts.

## Risks
The implementation is intentionally narrow: only glibc gets a real path lookup. Callers therefore must tolerate `nullptr`, and they are also trusting that `dladdr` on `SanitizerToolName` identifies the desired image in all supported link modes.

## Test/Build Signals
The compile-time `SANITIZER_GLIBC` branch is the main build signal. At runtime, a non-null `dli_fname` is the only direct success indicator.
