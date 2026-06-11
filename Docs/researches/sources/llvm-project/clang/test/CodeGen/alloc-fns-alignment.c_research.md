# Research: sources/llvm-project/clang/test/CodeGen/alloc-fns-alignment.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-fns-alignment.c`
Purpose: checks which standard allocation calls get return alignment information today: no special align attrs for `malloc/calloc/realloc`, dynamic `llvm.assume` for variable-align APIs, and direct `align N` on constant-alignment calls. Important symbols/config: wrappers around `malloc/calloc/realloc/aligned_alloc/memalign`; integration is builtin allocation modeling in Clang codegen after D118804 semantics. Risks/study notes: behavior intentionally differs by API and constant-vs-variable alignment, so simplification attempts can regress correctness.
