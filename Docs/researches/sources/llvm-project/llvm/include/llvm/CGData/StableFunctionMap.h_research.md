# Research: sources/llvm-project/llvm/include/llvm/CGData/StableFunctionMap.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/StableFunctionMap.h`
- Purpose: tracks functions by stable hash plus metadata needed for mergeability decisions, with support for lazy deserialization.
- Important symbols: `StableFunction`; `StableFunctionMap::StableFunctionEntry`; `EntryStorage` with `Offsets` and `once_flag` for per-hash lazy loading; APIs `getIdOrCreateForName`, `insert`, `merge`, `contains`, `at`, `size`, `finalize`.
- Dependencies/integration: uses structural hashing-related types, string interning maps, `MemoryBuffer`, and is the second major codegen-data payload kind.
- Risks/study notes: map is mutable even in const access because lazy loading materializes entries on demand; `finalize` trims content and blocks future insertion; `Buffer`-backed mode means some data may stay serialized until queried.
