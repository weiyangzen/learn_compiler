# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_mibmap.h

## Purpose
Declares the MemProf MIB map type and locked map value used to aggregate memory profile records by allocation stack id.

## Important APIs/Data Structures
Important structures include `LockedMemInfoBlock`, which contains a `StaticSpinMutex` and `llvm::memprof::MemInfoBlock`, and `MIBMapTy`, an `AddrHashMap<LockedMemInfoBlock *, 200003>`. It declares `InsertOrMerge`.

## Control Flow
The control-flow contract is that allocator code inserts records as allocations die or are dumped live, while serializers iterate or remove entries after locking as needed.

## Dependencies
Depends on sanitizer address hash map/spin mutex support and `profile/MemProfData.inc` for the profile record type.

## Integration Points
Integrates allocator aggregation, raw profile serialization, and text profile printing. It is the shared container type for profile data.

## Risks
Risks include fixed hash-map sizing, pointer ownership of `LockedMemInfoBlock`, and callers forgetting to lock entry mutexes before accessing mutable MIB contents.

## Test/Build Signals
Build signals are compile-time availability of `MemInfoBlock`. Tests should stress many stack ids and concurrent frees merging into the same stack id.

## Additional Notes
Additional notes: The map value is a pointer to `LockedMemInfoBlock`, so handle users must account for allocation and locking discipline outside the type alias itself. The large fixed bucket count reflects expected high cardinality from stack-id aggregation in allocation-heavy programs.
