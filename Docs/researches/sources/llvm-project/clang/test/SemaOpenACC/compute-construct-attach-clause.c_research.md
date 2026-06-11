# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-attach-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-attach-clause.c`
Purpose: C semantic coverage for `attach` on compute constructs. Important symbols/config: `struct S`, scalars, pointers, arrays, pointer arrays, members, sub-array rejections, and invalid standalone `loop` use. Dependencies/integration: verifies `attach` shares pointer-variable validation behavior with `deviceptr`/`attach` families but on compute constructs rather than combined loops. Risks/study notes: narrow and focused; useful to compare directly with `deviceptr` tests to isolate construct-vs-clause differences.
