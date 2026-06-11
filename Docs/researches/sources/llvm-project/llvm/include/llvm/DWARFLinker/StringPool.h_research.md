# Research: sources/llvm-project/llvm/include/llvm/DWARFLinker/StringPool.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/StringPool.h`
Purpose: concurrent string interning pool for DWARF linker paths/strings.

Key symbols/config: `StringEntry` alias, `StringPoolEntryInfo` hash/equality/create hooks using `xxh3_64bits`, and `StringPool` as a `ConcurrentHashTableByPtr` backed by `PerThreadBumpPtrAllocator`. Dependencies/integration: meant for parallel linker workloads where cross-thread interning is needed without coarse locking. Risks/study notes: `clear()` only resets allocator state; callers must ensure no live `StringRef`s into pool storage remain.
