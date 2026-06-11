# Research: sources/llvm-project/clang/test/Index/load-stmts.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/load-stmts.cpp`
Large statement/expression load-source regression covering condition declarations in `for`/`if`/`while`/`switch`, virtual and nonvirtual base specifiers, `typeid`, pseudo-destructors, dependent calls with explicit template arguments, placement new, functional and C-style casts, dependent construction, `__has_nothrow_assign`, constructor initializer lists, labels/computed goto, and `reinterpret_cast`. Integration requires `-frtti -fno-delayed-template-parsing` and is a broad statement-node coverage matrix; risk is high line sensitivity.
