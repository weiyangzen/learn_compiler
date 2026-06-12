# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Hexagon-DYLD/HexagonDYLDRendezvous.cpp

## Purpose
This file implements parsing and diffing of the Hexagon runtime-linker rendezvous data. It reads the inferior's rendezvous structure, walks its link map, records current shared objects, computes additions/removals, reads path strings, and discovers TLS layout metadata.

## Important APIs/data structures
`ResolveRendezvousAddress` uses `Process::GetImageInfoAddress` and an extra pointer read to locate the rendezvous structure. `Resolve` reads version, map address, break address, state, and linker base using target address size and padding around 32-bit words.

`ReadSOEntryFromMemory` decodes link-map entries as base, path, dynamic, next, and previous pointers. `TakeSnapshot`, `UpdateSOEntriesForAddition`, and `UpdateSOEntriesForDeletion` maintain `m_soentries`, `m_added_soentries`, and `m_removed_soentries`. `FindMetadata` locates `_thread_db_*` symbols and reads size/offset fields for TLS metadata.

## Control flow
Construction caches the executable path for filtering. `Resolve` locates or reuses `m_rendezvous_addr`, reads the current rendezvous structure, shifts current to previous, and calls `UpdateSOEntries`.

`UpdateSOEntries` snapshots on initial consistent state, snapshots and clears state on add/delete in-progress states, computes additions when the previous state was add, and computes removals when the previous state was delete. Link-map walks skip empty paths and the executable path.

## Dependencies
The implementation uses LLDB module, object file, symbol, symbol context, process, target, log, and status APIs. It depends on local declarations from `HexagonDYLDRendezvous.h`.

## Integration points
The parsed SOEntry lists feed `DynamicLoaderHexagonDYLD::RefreshModules`. `GetThreadInfo` feeds that plugin's TLS lookup path. `DumpToLog` integrates with LLDB dynamic-loader logging.

## Risks
The parser assumes a 4-byte rendezvous word size and target-pointer-sized addresses with padding; ABI changes can break parsing. `UpdateSOEntries` contains a state-reset workaround for add/delete transitions, which may mask unexpected state sequences. `ReadStringFromMemory` reads byte by byte and returns an empty string on any read failure, so missing path memory silently filters entries.

## Test/build signals
Runtime signals include `Resolve` returning true, valid logged rendezvous fields, link-map snapshots that exclude the executable, correct loaded/unloaded deltas after shared-library events, and `ThreadInfo::valid` becoming true when all four `_thread_db_*` metadata symbols are available.
