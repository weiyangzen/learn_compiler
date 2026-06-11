# Research: sources/llvm-project/clang/test/Sema/conversion-implicit-int-includes-64-to-32.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/conversion-implicit-int-includes-64-to-32.c`
Purpose: checks that `-Wimplicit-int-conversion` subsumes 64-to-32 precision-loss diagnostics and also warns on `int` to `char` narrowing. Structure mirrors the previous file.
Important symbols/config: same `test0`..`test3` and vector typedefs. Integration role: verifies warning-group composition rather than core conversion semantics. Risks/study notes: contrasts with `conversion-64-32.c` by expecting an extra warning in `test3`.
