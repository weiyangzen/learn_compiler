# Research: sources/llvm-project/clang/test/Index/getcursor-recovery.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/getcursor-recovery.cpp`
Recovery-AST cursor regression for invalid or unresolved calls. `testTypedRecoveryExpr1` mixes overloaded `foo` with missing `bar`, while `testTypedRecoveryExpr2` nests an invalid inner `foo(x)` inside a valid outer `foo(x, ...)`; runs use `-Xclang -frecovery-ast -Xclang -frecovery-ast-type`. Integration checks that recovered nodes still expose meaningful `OverloadedDeclRef` vs `DeclRefExpr` behavior; risk is that recovery semantics can shift when overload resolution or error recovery changes.
