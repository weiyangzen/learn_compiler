# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/DYLDRendezvous.h

## Purpose
`DYLDRendezvous.h` declares the POSIX runtime-linker rendezvous interface used by LLDB to observe shared-object state in an inferior. It documents the expected `r_debug` protocol and defines the local state model for snapshots, deltas, and TLS layout metadata.

## Important APIs and Data Structures
The public surface includes `Resolve()`, `IsValid()`, `GetRendezvousAddress()`, `GetLinkMapAddress()`, `GetBreakAddress()`, `GetLDBase()`, `GetThreadInfo()`, module iteration APIs, and load/unload delta iterators. Important structures are private `Rendezvous`, public `ThreadInfo`, public `SOEntry`, and the protected `SOEntryList`. Internal helpers include read primitives, remote-list update helpers, snapshot/delta routines, metadata lookup, and `RendezvousAction`.

## Control flow
The header defines a stateful object: construction binds a `Process`, `Resolve()` updates current and previous rendezvous snapshots, callers inspect action results through list iterators, and lazy TLS metadata is fetched on demand. Iterators expose stable lists for current, added, and removed shared objects after each successful resolve.

## Dependencies
The declarations depend on LLDB address types, `FileSpec`, `LoadedModuleInfoList`, `Process`, and `Log`. The file intentionally keeps most dependencies forward-declared while requiring full definitions for data members.

## Integration points
`DynamicLoaderPOSIXDYLD` owns a `DYLDRendezvous` instance and consumes its break address, loaded-module entries, unloaded-module entries, and thread metadata. Process plugins and targets provide the memory and module information needed by the implementation.

## Risks
The class owns raw `Process *` state and assumes the process outlives the rendezvous object. Equality for `SOEntry` is path-based, so duplicate mappings with identical file specs can be ambiguous. The API also exposes const iterators into internal lists, so consumers must not retain them across `Resolve()` calls.

## Test/build signals
Header health is signaled by successful POSIX-DYLD plugin builds and compilation of users such as `DynamicLoaderPOSIXDYLD.cpp`. Runtime signals include correct break address discovery, accurate load/unload deltas, and TLS lookup success in expression tests.
