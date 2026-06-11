# Research: sources/llvm-project/clang/test/CodeGen/nonnull.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nonnull.c`
Purpose: checks when `nonnull`/`returns_nonnull` become IR `nonnull`, and how `-fno-delete-null-pointer-checks` suppresses that strengthening.  
Important symbols/configuration: parameter attributes via spelling and declaration forms (`foo`, `bar`, `bar2`, `bar4`-`bar8`), `bar3` for nonnull return, transparent union case `bar6`.  
Dependencies/integration: semantic attributes, null-pointer optimization mode, ABI lowering of transparent unions.  
Risks/study notes: the test makes explicit that disabling null-check deletion also suppresses `nonnull` IR promises, because those promises would enable the same optimizations.
