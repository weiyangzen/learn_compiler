# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfCommon.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfCommon.h`
- Purpose: declares small common utilities for memprof classification and context hashing.
- Important symbols: `getAllocType(...)` maps lifetime/access metrics to an `AllocationType`; `computeFullStackId(ArrayRef<Frame>)` hashes an inline call stack.
- Dependencies/config: relies on `ModuleSummaryIndex.h` for `AllocationType` and on `Frame` from memprof types.
- Integration role: used where memprof records need consistent hot/cold classification or deduplication of equivalent contexts across modules.
- Risks: none visible in header beyond the obvious dependency on consistent `Frame` ordering/content for stable stack IDs.
- Study notes: this file is API-only; the real behavior lives in implementation not shown.
