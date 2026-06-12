# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_sync_test.cpp

## Purpose
This file tests `MetaMap` behavior for heap blocks and synchronization objects.

## Important APIs/data structures
It uses `MetaMap`, `MBlock`, `SyncVar`, processor caches, and runtime context helpers from `tsan_rtl.h`.

## Control flow
Tests allocate blocks, free ranges, create and look up sync variables, move metadata between memory ranges, and reset sync state. Assertions verify block sizes, sync addresses, chain behavior, and absence/presence after free or move.

## Dependencies
It depends on `tsan_sync.h`, `tsan_rtl.h`, and gtest.

## Integration points
The tested metadata map backs allocator report locations and mutex/atomic synchronization state in the runtime.

## Risks
Metadata chains combine block and sync entries in one shadow cell; free/move/reset operations can corrupt chains if ordering is wrong. Tests rely on aligned addresses matching `MetaMap::MoveMemory` assumptions.

## Test/build signals
Passing `MetaMap` tests validates core heap/sync metadata operations.
