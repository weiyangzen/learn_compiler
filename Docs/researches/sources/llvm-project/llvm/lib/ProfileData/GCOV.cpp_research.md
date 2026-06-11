# Research: sources/llvm-project/llvm/lib/ProfileData/GCOV.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/GCOV.cpp`
Purpose: reads `.gcno` / `.gcda`, reconstructs block and arc counts, and emits gcov-compatible annotated source or intermediate output.

- Important symbols: `GCOVFile::readGCNO` and `readGCDA` parse versioned gcov tags into `GCOVFunction`, `GCOVBlock`, and `GCOVArc` graphs; `GCOVFunction::propagateCounts` reconstructs on-tree arc counts iteratively using flow conservation; `GCOVBlock::getCyclesCount` estimates loop execution by repeated cycle cancellation.
- Reporting path: `Context` collects per-function and per-source summaries, builds per-line counts, annotates source text, prints branch/function summaries, and generates output filenames via `mangleCoveragePath` / `getCoveragePath`.
- Version/config handling: many parse branches are version-gated (`V407`, `V408`, `V800`, `V900`, `V1200`); options control demangling, branch info, block info, path mangling, stdout/no-output/intermediate modes, and source-prefix stripping.
- Dependencies/integration: uses LLVM filesystem/path support, MD5 for hashed filenames, demangling, and debug output; this is LLVM’s gcov-format compatibility layer rather than the clang/llvm mapping pipeline above.
- Risks/study notes: `.gcda`/`.gcno` checksum mismatches are fatal; graph recovery assumes a reducible/spanning-tree-like structure and only partially guards bad input; path normalization and prefix stripping affect output identity; `printSummary` divides by `summary.lines` and branch totals without explicit zero guards for the line case, so empty-source edge cases are worth checking.
