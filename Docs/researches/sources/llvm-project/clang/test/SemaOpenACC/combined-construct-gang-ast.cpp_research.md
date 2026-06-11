# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-gang-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-gang-ast.cpp`
Purpose: AST dump coverage for `gang` clause forms on combined constructs. Important symbols/config: `gang(dim:1)`, `gang(static:Val)`, repeated `gang` clauses, `gang(dim:1, static:Val)`, bare `gang`, asterisk size, templates with NTTP `One`, and explicit instantiation checks. Dependencies/integration: exercises AST node encoding of `num`, `dim`, `static`, and `*` operands across normal, dependent, and substituted expressions. Risks/study notes: very order-sensitive `CHECK-NEXT` script; best study file for the printed AST spelling of multi-argument `gang`.
