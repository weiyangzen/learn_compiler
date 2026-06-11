# Research: sources/llvm-project/clang/test/DebugInfo/Generic/compilation-dir.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/compilation-dir.c`
Purpose: validates `-fdebug-compilation-dir` handling, default directory capture, and path remapping in `DIFile`. Important config is the two spellings of `-fdebug-compilation-dir`, plus `-main-file-name` cases that distinguish remapped filename vs empty directory. Integration is source-path canonicalization into debug metadata; risk is path policy churn.
