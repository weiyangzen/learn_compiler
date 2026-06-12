# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/POSIX-DYLD/DYLDRendezvous.cpp

## Purpose
`DYLDRendezvous.cpp` implements LLDB's reader for the POSIX runtime linker's `r_debug` rendezvous protocol. It locates `_r_debug`, reads the link-map state from the inferior process, converts `link_map` entries into `SOEntry` records, detects additions/removals, and exposes thread-local-storage metadata needed by `DynamicLoaderPOSIXDYLD`.

## Important APIs and Data Structures
The central APIs are `Resolve()`, `GetAction()`, `UpdateSOEntriesFromRemote()`, `UpdateSOEntries()`, `TakeSnapshot()`, `AddSOEntries()`, `RemoveSOEntries()`, `ReadSOEntryFromMemory()`, `GetThreadInfo()`, and `FindMetadata()`. `Rendezvous` mirrors `struct r_debug`, while `SOEntry` mirrors one runtime `link_map`. `LoadedModuleInfoList` provides a remote-debug-server fast path when `Process::GetLoadedModuleList()` is supported.

## Control flow
`Resolve()` finds or reuses the rendezvous address, reads version/map/brk/state/ldbase with target word-size padding, updates previous/current snapshots, and then tries remote module enumeration before falling back to direct memory walking. `GetAction()` interprets state transitions into snapshot/add/remove/no-op actions, with a core-file special case and a duplicate `_r_debug` workaround for repeated `eAdd`. Snapshot and delta methods update `m_soentries`, `m_added_soentries`, and `m_removed_soentries`. TLS metadata is lazily read from `_thread_db_*` symbols.

## Dependencies
The implementation depends on `Process` memory reads, `Target` images and architecture triples, `ObjectFile` image-info lookup, `Platform` OS version, `LoadedModuleInfoList`, logging utilities, `FileSpec`, and LLVM path/container helpers.

## Integration points
`DynamicLoaderPOSIXDYLD` calls `Resolve()`, iterates loaded/unloaded entries, reads `GetBreakAddress()`, and uses `GetThreadInfo()` for TLS. The process plugin may provide image-info addresses, loaded module lists, memory regions, and file load addresses.

## Risks
Risk centers on ABI layout assumptions for `r_debug` and `link_map`, invalid remote memory, architecture-specific link-map fields, duplicate `_r_debug` definitions, Android linker load-bias bugs, and path matching for main executable filtering. Failed reads return false and can suppress module updates.

## Test/build signals
Build coverage comes through the POSIX-DYLD plugin. Useful behavioral signals are dynamic library load/unload tests, attach/core-file tests, Android API 21/22 linker tests, BSD main-executable filtering, remote `GetLoadedModuleList()` paths, and TLS expression evaluation.
