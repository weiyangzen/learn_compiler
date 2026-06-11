# Research: sources/llvm-project/clang/test/Analysis/conversion-tracking-notes.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/conversion-tracking-notes.c`
Tests note tracking for `alpha.core.Conversion` diagnostics. `track_assign` and `track_relational` verify the analyzer reports both the warning and the source notes that established the problematic values before lossy or sign-changing implicit conversions.
