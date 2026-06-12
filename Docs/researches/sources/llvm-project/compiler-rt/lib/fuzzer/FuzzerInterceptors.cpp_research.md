# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerInterceptors.cpp

## Purpose
Provides Linux-only weak libc interceptors for comparison/search functions when other sanitizer runtimes are not supplying interceptors. These wrappers feed comparison information into sanitizer weak hooks, enabling value-profile and dictionary guidance.

## Important APIs and Data Structures
Defines exported wrappers for `bcmp`, `memcmp`, `strncmp`, `strcmp`, `strncasecmp`, `strcasecmp`, `strstr`, `strcasestr`, and `memmem`. Real function pointers are stored through `DEFINE_REAL`, initialized with `dlsym`. Internal fallback implementations avoid recursion before initialization.

## Control Flow
A preinit function calls `fuzzerInit`, resolves real libc symbols using `RTLD_NEXT` and then `RTLD_DEFAULT`, and marks the interceptor layer initialized. Each wrapper calls the real function once initialized, then invokes the corresponding `__sanitizer_weak_hook_*` callback with caller PC and comparison/search details.

## Dependencies
Compiled only on `LIBFUZZER_LINUX`. Depends on `FuzzerPlatform.h`, `dlfcn.h`, sanitizer weak hook declarations, and `GET_CALLER_PC`.

## Integration Points
The weak hooks are implemented in `FuzzerTracePC.cpp`, which records memcmp/string information into value profiles and recent-compare tables used by `FuzzerMutate.cpp`.

## Risks
Symbol resolution can fail or resolve back to the wrapper, in which case interception is limited. Initialization recursion is guarded by assertions only in debug builds. ABI differences in libc functions can affect wrapper correctness.

## Test and Build Signals
Linux builds should include this file only when sanitizer interceptors are absent. Behavioral signals are increased compare-guided mutations and no recursion/crash during early process initialization.
