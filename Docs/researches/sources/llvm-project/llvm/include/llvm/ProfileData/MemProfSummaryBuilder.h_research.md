# Research: sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummaryBuilder.h

Source group: `group-006228-571cefc6d48c`
Grouped report: `Docs/researches/groups/group-006228-571cefc6d48c_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummaryBuilder.h`
- Purpose: declares the accumulator that builds `MemProfSummary` from raw or indexed memprof records.
- Important symbols: `Contexts` deduplicates full context IDs; `addRecord(const IndexedMemProfRecord &)`, `addRecord(const MemProfRecord &)`, and `getSummary()`; tracked aggregates are max total sizes by temperature and counts of total/cold/hot contexts.
- Dependencies/config: uses `MemProf.h` and `MemProfSummary.h`.
- Integration role: owned by `InstrProfWriter` while merging profiles so summary emission stays incremental.
- Risks: deduplication is essential because inline instances duplicate MIBs across functions; incorrect full-stack IDs would skew counts.
- Study notes: implementation not shown, but the header makes clear that summary building is context-based rather than record-count-based.
