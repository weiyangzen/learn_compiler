# Research: sources/llvm-project/clang/test/AST/ast-dump-static-operators.cpp

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-static-operators.cpp`
- Purpose: C++23 AST dump test for static call/subscript operators and how operator-call expressions are formed when the operator is static.
- Important symbols/config: `Functor::operator()`, `Functor::operator[]`, `get_functor`, `call_static_operators`; `RUN` uses `-std=c++23`; checks expect `CXXOperatorCallExpr` whose callee is a decayed function pointer to the static operator, with the object expression still passed as the first argument.
- Dependencies: C++23 static operator support, AST dumper formatting for operator calls, function-to-pointer decay, lvalue call expressions.
- Integration role: locks in AST shape for direct object calls and calls through function-returning object expressions when the selected operator member is static.
- Risks: this is new-language-surface behavior, so AST representation may still be refined; the surprising presence of the object operand despite a static operator is exactly the kind of detail likely to regress.
- Study notes: `z1/z2` vs `z3/z4` isolate the difference between variable and call-expression object operands while keeping the operator target identical.
