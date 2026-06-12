# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_mibmap.cpp

## Purpose
Implements insertion and merge behavior for MemProf's map from allocation stack id to `MemInfoBlock`. It is the aggregation layer for deallocated and live allocation records.

## Important APIs/Data Structures
The important API is `InsertOrMerge(uptr Id, const MemInfoBlock &Block, MIBMapTy &Map)`. It uses `LockedMemInfoBlock` entries protected by a spin mutex.

## Control Flow
The flow looks up or creates the map entry for a stack id, locks the entry, and either stores the first block or merges the new allocation summary into the existing `MemInfoBlock`.

## Dependencies
Depends on `memprof_mibmap.h` and `profile/MemProfData.inc` for `MemInfoBlock` merge semantics. It uses sanitizer `AddrHashMap` handles from the typedef.

## Integration Points
Integrates with `memprof_allocator.cpp` deallocation/live-block insertion and `memprof_rawprofile.cpp` serialization, which later iterates or removes the map entries.

## Risks
Risks include missing locking around per-entry merges, map growth under many unique stack ids, and ownership of histogram memory when merged blocks contain histogram data.

## Test/Build Signals
Build signals are linkage with allocator and raw-profile sources. Tests should allocate from repeated and distinct call stacks, then verify merged counts, sizes, lifetimes, and histograms.

