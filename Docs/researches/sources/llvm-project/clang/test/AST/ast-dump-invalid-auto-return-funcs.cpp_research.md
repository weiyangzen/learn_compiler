# Research: sources/llvm-project/clang/test/AST/ast-dump-invalid-auto-return-funcs.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-invalid-auto-return-funcs.cpp`
- Purpose: recovery-AST test for invalid `auto` return deduction/placeholder return types.
- Important symbols/configuration: uses `-frecovery-ast` and intentionally undefined return types/expressions in free functions and methods (`s2`/`s3`/`s4`, `foo2`/`foo3`/`foo4`), while contrasting valid placeholder forms (`s1`, `s5`, `foo1`, `foo5`). Checks expect `invalid` markings and fallback-to-`int` behavior in some cases.
- Integration/risk/study notes: documents current recovery behavior rather than ideal semantics; the FIXME explicitly questions fallback return typing. Useful for tooling that must inspect invalid ASTs without crashing.
