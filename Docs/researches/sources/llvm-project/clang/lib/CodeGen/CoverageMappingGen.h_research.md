# Research: sources/llvm-project/clang/lib/CodeGen/CoverageMappingGen.h

Source group: `group-004890-2e51079731e8`
Grouped report: `Docs/researches/groups/group-004890-2e51079731e8_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CoverageMappingGen.h`
- Purpose: public declarations for coverage-mapping support shared across codegen, including preprocessor-collected skipped-source metadata and module/function-level coverage emitters.
- Important symbols:
  - `SkippedRange` models skipped source with `Kind`, `PrevTokLoc`, and `NextTokLoc`; comment vs empty-line vs PP-skipped ranges are distinguished.
  - `CoverageSourceInfo` inherits `PPCallbacks`, `CommentHandler`, and `EmptylineHandler`; it is the collector used by the `.cpp` visitor logic.
  - `CoverageMappingModuleGen` owns cross-function state: file-ID table, deferred function names, and serialized function records.
  - `CoverageMappingGen` is the per-function façade that emits either real counter mappings or zero-counter mappings for unused functions.
- Dependencies/configuration:
  - Exposes `llvm::coverage::SystemHeadersCoverage` CLI option from the implementation namespace.
  - Uses Clang preprocessor/source APIs and LLVM `DenseMap`, `GlobalValue`, and `raw_ostream`.
- Integration role:
  - Header boundary between the rest of Clang CodeGen and the large implementation in `CoverageMappingGen.cpp`.
  - Separates TU-wide accumulation (`CoverageMappingModuleGen`) from per-function emission (`CoverageMappingGen`), matching how codegen sees functions incrementally but emits module globals later.
- Risks:
  - `CoverageMappingGen` stores raw pointers to `CounterMap` and `MCDCState`; the constructor split makes null-validity mode-dependent, so callers must choose the right entrypoint.
  - `CoverageSourceInfo::getSkippedRanges` exposes mutable storage directly.
- Study notes:
  - Useful map of responsibilities: `CoverageSourceInfo` = collect lexical skips, `CoverageMappingGen` = function walk, `CoverageMappingModuleGen` = final binary records.
