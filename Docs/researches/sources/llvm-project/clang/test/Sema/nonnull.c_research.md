# Research: sources/llvm-project/clang/test/Sema/nonnull.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/nonnull.c`
- Purpose: extensive coverage for `nonnull` and `returns_nonnull` attributes, including parameter indexing, transparent unions, redeclarations, varargs, optimizer-facing comparisons, and bounds errors.
- Key symbols: `Class_init`, `baz*`, `vararg*`, `evil_nonnull_func`, `returns_nonnull_whee`, `gh176638_*`.
- Integration/risk/study: one of the central attribute-warning suites in Sema; it spans declaration validation, call diagnostics, null-comparison tautology warnings, and return-value contracts.
