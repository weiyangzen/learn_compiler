# Research: sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.h

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/InterferenceCache.h`
- Purpose: declares the interference cache API and its cursor-based query model.
- Important symbols: `InterferenceCache::Entry` stores per-physreg cached state, regunit iterators/tags, and per-block `BlockInterference`; `Cursor` is the public handle that pins an `Entry` via refcount and exposes `moveToBlock()`, `hasInterference()`, `first()`, `last()`.
- Dependencies: built on `LiveInterval`, `LiveIntervalUnion`, `SlotIndexes`, forward declarations for `LiveIntervals`, `MachineFunction`, and `TargetRegisterInfo`.
- Integration role: provides bounded-memory, reusable analysis storage for clients that need a small number of active physreg cursors; `getMaxCursors()` reflects the hard `CacheEntries = 32` limit.
- API behavior: `Cursor::setPhysReg()` releases the old entry before acquiring a new one so the system can safely sustain up to `CacheEntries` live cursors without deadlocking cache replacement.
- Risks: entries with active refs cannot be recycled; misuse by holding too many live cursors can exhaust the fixed pool. The cache is explicitly non-copyable and owns raw allocated `PhysRegEntries`.
- Study notes: header comments describe the data model well; the implementation relies on tag invalidation rather than eager recomputation, so “valid” means underlying LIU tags still match.
