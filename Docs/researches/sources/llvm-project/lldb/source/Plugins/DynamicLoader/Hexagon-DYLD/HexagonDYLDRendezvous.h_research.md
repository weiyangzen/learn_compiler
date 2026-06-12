# Research: sources/llvm-project/lldb/source/Plugins/DynamicLoader/Hexagon-DYLD/HexagonDYLDRendezvous.h

## Purpose
This header declares the Hexagon runtime-linker rendezvous reader. It abstracts the inferior process's `r_debug`-style structure, snapshots the link map, computes loaded/unloaded shared-object deltas, and provides TLS metadata needed by the Hexagon dynamic-loader plugin.

## Important APIs/data structures
`HexagonDYLDRendezvous::Rendezvous` caches version, link-map address, breakpoint address, state, and runtime-linker base. `ThreadInfo` stores pthread/DTV layout offsets for TLS lookup. `SOEntry` models one link-map entry with link address, base address, path pointer, dynamic section, next/prev pointers, and resolved path.

Public APIs include `Resolve`, `IsValid`, address/state accessors, `SetRendezvousAddress`, `SetBreakAddress`, `GetThreadInfo`, load/unload predicates, full/loaded/unloaded iterators, and `DumpToLog`.

Protected helpers read words, pointers, strings, and `SOEntry` records from process memory; update current entries; snapshot the link map; and find thread metadata symbols.

## Control flow
Clients call `Resolve` at startup and each runtime-linker breakpoint. `Resolve` reads the rendezvous structure, stores previous/current state, and updates `SOEntry` lists. Depending on transition state, the object either snapshots all current entries, computes additions, or computes deletions.

## Dependencies
The header depends on LLDB address/types definitions and forward-declares `lldb_private::Process`. Standard dependencies include `PATH_MAX`, lists, maps, and strings.

## Integration points
`DynamicLoaderHexagonDYLD` owns this class and uses its iterators to update LLDB modules. TLS lookup in the plugin depends on `GetThreadInfo`, which reads inferior-provided `_thread_db_*` metadata.

## Risks
The structure layout is described as not binary-compatible; parsing relies on explicit reads and target address size. Equality compares `SOEntry` by path only, which can conflate distinct mappings of the same file. Snapshot correctness depends on rendezvous state transitions being observed in order.

## Test/build signals
Build signals are successful compilation with the Hexagon plugin. Runtime signals are valid rendezvous address resolution, nonzero link-map address, correct added/removed iterator contents after load/unload events, and valid `ThreadInfo` after `_thread_db_*` symbols are loaded.
