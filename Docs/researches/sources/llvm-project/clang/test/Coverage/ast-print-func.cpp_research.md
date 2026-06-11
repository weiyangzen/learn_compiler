# Research: sources/llvm-project/clang/test/Coverage/ast-print-func.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/ast-print-func.cpp`
- Purpose: AST-print round-trip test for function declarations/definitions with trailing return types and local `extern` declarations.
- Important symbols/config: two-stage `-ast-print` then `diff`; `func_01`, `func_02`, `func_03`.
- Dependencies/integration/risk: Part of AST pretty-printer stability suite. Risk is printer/parser non-idempotence.
