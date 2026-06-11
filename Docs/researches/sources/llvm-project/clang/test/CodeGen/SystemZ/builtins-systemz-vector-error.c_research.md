# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-error.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-vector-error.c`
Purpose: Large sema-only negative test for SystemZ vector builtins with immediate operands. Important symbols are the grouped `test_core`, `test_integer`, `test_string`, and `test_float` functions, each asserting out-of-range or non-constant immediate diagnostics. Integration role is protecting builtin argument validation across many APIs. Risk/study note: it has no codegen value directly, but it documents valid immediate domains for study.
