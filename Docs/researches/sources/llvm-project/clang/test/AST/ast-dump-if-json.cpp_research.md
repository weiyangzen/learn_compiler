# Research: sources/llvm-project/clang/test/AST/ast-dump-if-json.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-if-json.cpp`
- Purpose: JSON AST coverage for the evolving `IfStmt` feature set in C++23.
- Important symbols/configuration: one function `func` exercises plain `if`, `if/else`, chained `else if`, `if constexpr`, condition variables, init-statements, `if consteval`, negated `if not consteval`, and else branches. Checks pin JSON booleans like `hasElse`, `isConstexpr`, `hasVar`, `hasInit`, `isConsteval`, and `constevalIsNegated`.
- Integration/risk/study notes: this is a schema contract for AST JSON consumers parsing control flow. Risk is high around new language-feature flags and nesting structure, but the file is a good study matrix of modern `IfStmt` encodings.
