# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/NativeProcessELF.cpp

## Purpose
`NativeProcessELF.cpp` implements ELF-specific native process helpers shared by POSIX-like process plugins. It reads auxv, discovers the dynamic linker debug structure, enumerates SVR4 loaded libraries, and clears ELF-related caches after exec/stop changes.

## Important APIs/data structures
Key methods are `GetAuxValue`, `GetSharedLibraryInfoAddress`, templated `GetELFImageInfoAddress`, templated `ReadSVR4LibraryInfo`, `GetLoadedSVR4Libraries`, `NotifyDidExec`, and `DoStopIDBumped`. Important data structures include `AuxVector`, `ELFLinkMap<T>`, `SVR4LibraryInfo`, cached `m_aux_vector`, cached `m_shared_library_info_addr`, and `m_mem_region_cache`.

## Control flow
Auxv is read lazily through subclass-provided `GetAuxvData` and parsed with the process byte order/address size. Shared-library info discovery uses `AT_PHDR`, `AT_PHENT`, and `AT_PHNUM` to scan program headers, compute load bias from `PT_PHDR`, find `PT_DYNAMIC`, then locate `DT_DEBUG` and return the address of its pointer field. Loaded-library enumeration reads `r_debug.r_map`, walks the link-map list, reads each name string, and keeps entries with names and nonzero bases.

## Dependencies
The implementation depends on `NativeProcessELF.h`, LLDB `DataExtractor`, process memory read APIs, POSIX `PATH_MAX`, LLVM ELF definitions, LLVM `Expected`, and POSIX logging.

## Integration points
`NativeProcessNetBSD` inherits this behavior and supplies `GetAuxvData`, memory IO, byte order, and address size. GDB remote library-list support can consume `GetLoadedSVR4Libraries`.

## Risks
Malformed or changing inferior memory can break link-map walking. The code assumes `r_debug.r_map` is at `address + address_size`. `NotifyDidExec` resets only the shared-library info address, while aux vector freshness depends on process behavior. `DoStopIDBumped` clears memory-region cache but not auxv.

## Test/build signals
Signals include 32-bit and 64-bit template instantiation, valid/invalid auxv, missing `PT_DYNAMIC` or `DT_DEBUG`, unreadable memory, empty link maps, and cache clearing after exec/stop ID changes.
