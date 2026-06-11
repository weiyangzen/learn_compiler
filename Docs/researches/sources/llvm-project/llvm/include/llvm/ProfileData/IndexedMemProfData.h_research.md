# Research: sources/llvm-project/llvm/include/llvm/ProfileData/IndexedMemProfData.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/IndexedMemProfData.h`

- Purpose: defines the compact indexed in-memory representation for MemProf data and declares the writer entry point for emitting it.
- Important symbols/config:
  - `memprof::IndexedMemProfData`: maps of `Records`, `Frames`, and `CallStacks`.
  - Dedup helpers: `addFrame`, `addCallStack`.
  - Stable-ish IDs: `hashFrame` and `hashCallStack` use truncated 8-byte BLAKE3 via `HashBuilder`.
  - Writer API: `writeMemProf(...)`, which can also emit `DataAccessProfData` and `MemProfSummary`.
- Dependencies: uses `InstrProf.h`, `MemProf.h`, `DataAccessProf.h`, BLAKE3, and LLVM hash utilities.
- Integration role: canonicalizes/deduplicates MemProf components before serialization into indexed profile output.
- Risks:
  - IDs are hash-derived and persisted in some format versions; collision probability is low but non-zero.
  - The header notes version-specific persistence semantics up to MemProf Version 2, so format consumers must treat IDs as lookup keys, not semantic payload.
- Study notes: focus on the dedup/indexing design: records reference call stacks, call stacks reference frames, and hashes are the canonical IDs.
