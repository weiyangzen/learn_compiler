# Research: sources/llvm-project/clang/test/Driver/armv8.1m.main.s

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/armv8.1m.main.s`
Purpose: assembly-level negative coverage showing which instructions must be rejected under `armv8-m.main` and various Armv8.1-M extension subsets. Integration role: complements the previous driver test by verifying that chosen feature sets actually gate instruction acceptance; risk is backend/assembler diagnostic position stability.
