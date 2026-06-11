# Research: sources/llvm-project/llvm/lib/CAS/OnDiskDataAllocator.cpp

Source group: `group-006267-c8e06fb66885`
Grouped report: `Docs/researches/groups/group-006267-c8e06fb66885_research.md`

## `sources/llvm-project/llvm/lib/CAS/OnDiskDataAllocator.cpp`
- Purpose: implements a file-backed allocator table for arbitrary byte ranges stored inside a `DatabaseFile`.
- Important symbols: internal `DataAllocatorHandle`, `OnDiskDataAllocator::create()`, `allocate()`, `get()`, `getUserHeader()`, `size()`, and `capacity()`.
- Dependencies/integration: uses `DatabaseFile`, `MappedFileRegionArena`, and optional `OnDiskCASLogger`; the table stores a generic table header, allocator metadata, user header bytes, and then allocated records.
- Risks: supported behavior is fully compiled out when `LLVM_ENABLE_ONDISK_CAS` is false. Bounds checking in `get()` is critical because offsets are file-relative and shared with higher-level storage records.
- Study notes: user-header support is important; `OnDiskGraphDB` uses it to persist aggregate standalone-storage size.
