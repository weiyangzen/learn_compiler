# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-atomic-construct.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-atomic-construct.cpp`
Purpose: checks AST-print output for OpenACC atomic constructs and optional `if` clauses. Important symbols are `foo` and `foo2`, covering `read`, `write`, `update`, default atomic, `capture`, and braced capture forms. Risk/study note: printer spacing appears slightly inconsistent in some expected lines (`pragma` vs `#pragma`), so this doubles as documentation of current output quirks.
