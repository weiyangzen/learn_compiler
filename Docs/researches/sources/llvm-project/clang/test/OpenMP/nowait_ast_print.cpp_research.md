# Research: sources/llvm-project/clang/test/OpenMP/nowait_ast_print.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/nowait_ast_print.cpp`
- Purpose: OpenMP 6.0 AST dump/print and PCH round-trip test for the new `nowait` clause form on `target`, including optional boolean argument.
- Important symbols/config: `nowait()` function contains `target nowait`, `nowait(false)`, `nowait(true)`, and `nowait(A > 5)`. `DUMP` checks `OMPNowaitClause` plus stored expressions; `PRINT` checks normalized source output.
- Dependencies/integration/risk: covers parsing, AST storage, printing, and serialization. Good reference for clause-expression representation beyond legacy flag-style clauses.
