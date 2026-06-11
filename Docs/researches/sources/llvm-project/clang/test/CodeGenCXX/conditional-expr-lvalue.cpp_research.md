# Research: sources/llvm-project/clang/test/CodeGenCXX/conditional-expr-lvalue.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/conditional-expr-lvalue.cpp`
Smoke test for lvalue conditional expressions in assignment and member access, including `const` objects and a prvalue-returning branch. `f` and `test0::foo` are the only visible entry points; the study note is that this protects value-category preservation in CodeGen rather than broad semantics.
