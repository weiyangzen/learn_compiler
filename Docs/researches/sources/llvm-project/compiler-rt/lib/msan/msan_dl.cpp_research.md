# Research: sources/llvm-project/compiler-rt/lib/msan/msan_dl.cpp

## Purpose
Provides helper functions that unpoison data returned by dynamic loader APIs such as `dladdr` and glibc `dladdr1`.

## Important APIs/Data Structures
Exports `UnpoisonDllAddrInfo(void *info)` and, on glibc, `UnpoisonDllAddr1ExtraInfo(void **extra_info, int flags)`. It handles `Dl_info`, `ElfW(Sym)`, and `link_map` structures.

## Control Flow
`UnpoisonDllAddrInfo` unpoisons the `Dl_info` struct and any non-null filename or symbol-name strings. The glibc extra-info helper checks `RTLD_DL_SYMENT` to unpoison an `ElfW(Sym)` pointer and object, or `RTLD_DL_LINKMAP` to unpoison the pointed `link_map` and walk forward/backward through linked maps, unpoisoning each map and name.

## Dependencies
Depends on system dynamic-linking headers `dlfcn.h`, `elf.h`, and `link.h`, plus `msan_poisoning.h` for `__msan_unpoison` and sanitizer `internal_strlen`.

## Integration Points
Called by `dladdr` and `dladdr1` interceptors in `msan_interceptors.cpp` after successful real dynamic-loader calls.

## Risks
The helper trusts dynamic loader data structures and follows `link_map` links. Platform differences are guarded with `SANITIZER_GLIBC`, but ABI drift in loader structs or flags could leave output partially poisoned.

## Test/Build Signals
Build signal depends on dynamic loader headers and glibc guards. Runtime tests using `dladdr`, `dladdr1`, symbol lookup, or loaded-library introspection validate the unpoisoning behavior.
