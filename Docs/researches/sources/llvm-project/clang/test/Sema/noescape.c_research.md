# Research: sources/llvm-project/clang/test/Sema/noescape.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/noescape.c`
- Purpose: tests `noescape` as part of function type compatibility.
- Key symbols: plain and noescape-qualified function pointers, mixed-parameter functions `func_ne`/`func_en`, ternary expressions in `test0`.
- Integration/risk/study: demonstrates that `noescape` affects function-pointer assignability, not just optimization metadata.
