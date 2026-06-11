# Research: sources/llvm-project/clang/test/Index/ms-if-exists.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/ms-if-exists.cpp`
MS-extension token-annotation test around `__if_exists` and `__if_not_exists` inside a function template. The checked tokens cover the template type `T`, member access `t.foo()`, and local declaration `int *i = t;`; config uses `-fms-extensions -fno-ms-compatibility -fno-delayed-template-parsing`. Integration is token-to-cursor mapping in extension-gated conditional parsing.
