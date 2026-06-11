# Research: sources/llvm-project/clang/test/Coverage/ast-print-temp-func.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/ast-print-temp-func.cpp`
- Purpose: AST-print round-trip test for function templates with redeclarations and explicit specializations.
- Important symbols/config: `func_01`, `func_02`, `main_01`, `main_02`; repeated declarations intentionally stress canonical printing.
- Dependencies/integration/risk: Guards pretty-printer handling of specialization declarations independent of definitions.
