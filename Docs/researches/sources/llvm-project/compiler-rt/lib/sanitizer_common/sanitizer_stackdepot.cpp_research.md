# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stackdepot.cpp

## Purpose
Implements the global sanitizer stack depot using a hash table of stack nodes backed by `StackStore`, including optional background compression.

## Important APIs/Data Structures
- `StackDepotNode` stores stack hash, collision link, and `StackStore::Id`.
- `StackDepot` is `StackDepotBase<StackDepotNode, 1, kTabSizeLog>`.
- `useCounts` is a two-level map kept separate from hot nodes.
- `CompressThread` owns optional asynchronous compression state.

## Control Flow
`StackDepotPut` delegates to the generic depot. On insertion, `StackDepotNode::store` hashes/stores the trace and notifies compression if a block became complete. Compression either runs synchronously or starts a background thread depending on `common_flags()->compress_stack_depot`. Fork locking stops the compression thread, locks all blocks, and later unlocks/restarts eligibility.

## Dependencies
Depends on sanitizer hash, atomics, mutexes, flags, semaphores/thread creation, `StackStore`, and `StackDepotBase`.

## Integration Points
This is the central stack ID service for sanitizer metadata and reports. `StackDepotPrintAll` integrates with debug dumping; stats feed runtime memory reports.

## Risks
Compression thread lifecycle must be coordinated with fork and shutdown. `StackDepotNode::eq` compares only hash, relying on low collision risk rather than full stack equality in this version. Background compression uses sanitizer thread primitives and may fall back to synchronous compression.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Tests should exercise compression modes, fork lock/unlock in parent and child, use counts, duplicate insertion, and shutdown of the background thread.
