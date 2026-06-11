# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.h`
- Purpose: declarations for CSKY constant-pool support and target streamers.
- Important symbols: `CSKYConstantPool`, `CSKYTargetStreamer`, `CSKYTargetAsmStreamer`, and `DenseMapInfo<CSKYTargetStreamer::SymbolIndex>`.
- Data structures: `CSKYConstantPool` stores `ConstantPoolEntry` vectors plus a cache of integer constants; `CSKYTargetStreamer` owns the pool and a `DenseMap` keyed by symbol/specifier.
- Integration role: bridges generic `MCStreamer` with CSKY-specific constant-pool and attribute semantics.
- Risks/study notes: `DenseMapInfo` uses the same `{nullptr, S_Invalid}` sentinel for empty and tombstone keys, which is atypical and worth scrutiny because dense maps normally require distinct keys.
