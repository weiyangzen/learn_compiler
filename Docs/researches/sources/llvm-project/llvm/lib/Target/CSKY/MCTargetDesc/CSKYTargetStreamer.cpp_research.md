# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYTargetStreamer.cpp`
- Purpose: implements CSKY-specific target streamer and constant-pool emission.
- Important symbols: `CSKYConstantPool::emitAll`, `addEntry`, `clearCache`; `CSKYTargetStreamer::addConstantPoolEntry`, `emitCurrentConstantPool`, `finish`; asm streamer attribute emitters.
- Constant-pool behavior: caches plain integer constants by value and symbol/specifier-based entries by `(symbol, specifier)` via `ConstantMap`; supports optional `AdjustExpr` rewriting for specifier expressions.
- Integration role: used by MC streaming to accumulate per-section constant-pool entries and emit `.csky_attribute` directives for asm output.
- Output details: emits `MCDR_DataRegion` / `MCDR_DataRegionEnd`, aligns each entry to its natural size, labels it, then emits the value.
- Risks/study notes: `ConstantCounter` only tracks whether anything was added, not current pool size; cache reuse differs for raw constants versus symbol-based expressions; attribute hooks in base streamer are mostly stubs.
