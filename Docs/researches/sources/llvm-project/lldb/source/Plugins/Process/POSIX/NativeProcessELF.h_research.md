# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/NativeProcessELF.h

## Purpose
`NativeProcessELF.h` declares an abstract native process base class that adds ELF dynamic-linker and auxv behavior to `NativeProcessProtocol`.

## Important APIs/data structures
`NativeProcessELF` provides `GetAuxValue`, `DoStopIDBumped`, protected `ELFLinkMap<T>`, `GetSharedLibraryInfoAddress`, templated `GetELFImageInfoAddress`, `GetLoadedSVR4Libraries`, templated `ReadSVR4LibraryInfo`, and `NotifyDidExec`. It stores an `AuxVector`, optional shared-library info address, and a memory-region/file cache.

## Control flow
Subclasses implement platform-specific process operations such as auxv and memory reads. This base class uses those operations to lazily parse ELF metadata and SVR4 library lists.

## Dependencies
The header depends on POSIX logging, `AuxVector`, `NativeProcessProtocol`, `MemoryRegionInfo`, LLVM ELF definitions, and `<optional>`.

## Integration points
NetBSD and other ELF native process plugins can inherit this base to get shared library enumeration and auxv parsing. Explicit extern template declarations keep 32-bit and 64-bit image-info implementations centralized in the `.cpp`.

## Risks
The memory-region cache is protected data shared with subclasses, so cache invalidation responsibilities must be understood. Template APIs rely on matching ELF word size to process address size.

## Test/build signals
Build signals include explicit template definitions matching declarations. Runtime signals include shared library list support through `NativeProcessProtocol` extension paths.
