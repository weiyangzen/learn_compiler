# Research: sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform-crash.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform-crash.cpp`
Recovery-AST crash test around failed call transformation through `operator->`. `call()->run(undef)` combines an arity mismatch on `call` with an undeclared identifier after tree transformation; dependencies are `-frecovery-ast -frecovery-ast-type`. Integration role is ensuring template/recovery AST paths stay structurally sound after errors.
