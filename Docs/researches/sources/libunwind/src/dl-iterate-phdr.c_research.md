# Research: sources/libunwind/src/dl-iterate-phdr.c

## Purpose
Provides an Android-compatibility implementation of `dl_iterate_phdr()` for API levels before 21, allowing libunwind to enumerate loaded ELF objects when libc does not export the function.

## Important APIs/Data Structures
Exports `dl_iterate_phdr()`. It uses `struct map_iterator`, `struct dl_phdr_info`, `Elf_W(Ehdr)`, and a cached `unw_iterate_phdr_impl` function pointer looked up with `dlsym()`.

## Control Flow
On first use it tries to resolve the libc implementation with `dlsym(RTLD_NEXT, "dl_iterate_phdr")`. If found, it delegates. Otherwise it iterates `/proc/self/maps`, filters readable mappings whose base points at a valid ELF header and canonical `dladdr()` base, synthesizes a `dl_phdr_info`, and invokes the user callback.

## Dependencies
Depends on `libunwind_i.h`, `os-linux.h`, Android `dlfcn`/`link` APIs, and the generic ELF-width macros.

## Integration Points
This is consumed by DWARF proc-info discovery in `Gfind_proc_info-lsb.c`, where the local unwinder must inspect all loaded modules.

## Risks
The fallback is Linux/Android-specific and relies on `/proc/self/maps` plus `dladdr()` behavior. Incorrect canonicalization could cause duplicate or missing module callbacks.

## Test/Build Signals
Relevant validation is on pre-21 Android: module enumeration should find the main binary and DSOs consistently enough for local unwinding and symbol resolution.
