# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-3.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-3.cpp`
Purpose: tests imaginary literals, overloaded compound assignment, GNU conditional `?:`, statement expressions, `__builtin_choose_expr`, and va_list builtins in templates. Key symbols are `ImaginaryLiteral0`, `PlusEquals0`, `Conditional0`, `StatementExpr0`, `Choose0`, and `VaArg0`-`VaArg3`; integration is GNU/target-specific builtin semantics, with risk around ABI-specific va_list rules.
