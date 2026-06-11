# Research: sources/llvm-project/clang/test/AST/ast-dump-overloaded-operators.cpp

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-overloaded-operators.cpp`
Purpose: verifies AST dumping of overloaded operator calls, both directly and after PCH serialization/deserialization.

Important symbols/config:
- `enum E`, `operator+(E,E)`, `operator,(E,E)`, and `test()`.
- Two `RUN` modes: plain `-ast-dump` and `-emit-pch` followed by `-include-pch ... -ast-dump-all /dev/null`.
- Checks target `CXXOperatorCallExpr`, `ImplicitCastExpr` with `FunctionToPointerDecay`, and `DeclRefExpr` to the overloaded operators.

Dependencies/integration role:
- Covers C++ operator overload resolution plus AST serialization stability.
- Ensures operator-call shape and callee references survive import/deserialization; the regex allows optional `imported` annotations.

Risks/study notes:
- Strict-whitespace checking makes formatting changes visible.
- Important detail: overloaded comma is represented as `CXXOperatorCallExpr`, not as builtin comma semantics.
