# Research: sources/llvm-project/clang/test/OpenMP/split_diag_errors.c

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_diag_errors.c`
Negative diagnostic suite for `split`, selected by preprocessor flags so each `RUN` line isolates a specific failure. It checks missing required `counts`, negative counts, non-integer constant expressions, non-`for` associated statements (`while`), and multiple bad counts producing multiple diagnostics. Dependencies are directive parsing and delayed semantic validation. Risk is either under-reporting or collapsing multiple clause errors; study the macro-controlled structure as a pattern for isolated diagnostic tests.
