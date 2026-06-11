# Research: sources/llvm-project/clang/test/Sema/matrix-col-major-builtin-disable.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/matrix-col-major-builtin-disable.c`
- Purpose: ensures column-major builtins are rejected when compilation uses `-fmatrix-memory-layout=row-major`.
- Key symbols: `__builtin_matrix_column_major_load` and `_store`; single matrix typedef `sx5x10_t`.
- Integration/risk/study: this is a feature-flag interaction test for builtins, not general matrix typing; changes to option naming or diagnostic wording will affect it.
