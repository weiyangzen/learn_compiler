# Research: sources/llvm-project/llvm/include/llvm/Analysis/MemoryLocation.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MemoryLocation.h`
- Purpose: defines the canonical memory-region descriptor used by alias analysis and memory analyses.
- Important symbols: `LocationSize` (precise vs upper-bound vs after-pointer/before-or-after-pointer), `MemoryLocation` (`Ptr`, `Size`, `AATags`), `get(...)` factories for loads/stores/atomics/memintrinsics/call arguments, `getAfter`, `getBeforeOrAfter`, `getWithNewPtr`, `getWithoutAATags`, `DenseMapInfo` specializations.
- Dependencies: uses metadata/AAMD tags and `TypeSize`; factory APIs depend on IR instruction classes and `TargetLibraryInfo`.
- Integration role: shared value object passed through AA, MemorySSA, MemDep, and object-size logic.
- Risks/study notes: `LocationSize` encodes precision/scalable/unknown state into bits, so raw comparisons are meaningful only through the provided API; the distinction between precise and imprecise upper bounds is essential for sound alias reasoning.
