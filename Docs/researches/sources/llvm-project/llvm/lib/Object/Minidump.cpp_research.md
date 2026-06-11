# Research: sources/llvm-project/llvm/lib/Object/Minidump.cpp

Source group: `group-006368-358036b78c57`
Grouped report: `Docs/researches/groups/group-006368-358036b78c57_research.md`

## `sources/llvm-project/llvm/lib/Object/Minidump.cpp`

Purpose: implementation of `MinidumpFile` helpers for parsing stream directories, UTF-16 strings, memory info lists, and memory64 lists from minidump files.

Important symbols/configuration:
- `getRawStream(StreamType)` looks up a stream via `StreamMap`; exception streams are handled separately because multiple can exist.
- `getString(size_t Offset)` reads a minidump UTF-16 string as `[u32 byte_length][UTF-16 payload]`, validates even byte size, then converts to UTF-8.
- `getMemoryInfoList()` parses `MemoryInfoListHeader`, then slices the entry array using `SizeOfHeader`, `SizeOfEntry`, and `NumberOfEntries`.
- `getDataSlice()` is the central range-check helper; it detects overflow and EOF.
- `MinidumpFile::create()` validates header signature/version, parses directory entries, checks each stream payload range, ignores dummy unused zero-sized streams, allows multiple exception streams, and rejects duplicate non-exception stream types or invalid DenseMap sentinel keys.
- `getMemory64List()` validates header and descriptor table, then builds a fallible iterator over memory64 descriptors backed by the data at `BaseRVA`.

Dependencies/integration:
- Uses `llvm::minidump` struct definitions, `ConvertUTF` for UTF-16 to UTF-8, and LLVM `Expected`/iterator-range utilities.
- Provides object-level parsing utilities for higher-level minidump consumers, especially debuggers and crash-dump tooling.

Risks:
- Correctness depends on strict RVA/size validation; this file mostly does that well through `getDataSlice`.
- `getMemory64List()` explicitly checks the first descriptor’s `DataSize` against `BaseRVA`, but full iteration safety depends on the iterator implementation not shown here.

Study notes:
- The core pattern is: header/descriptor parse via `getDataSliceAs`, then strict slicing before any interpretation.
- Exception streams are a special-case design point: unlike most stream types, duplicates are allowed and preserved.
