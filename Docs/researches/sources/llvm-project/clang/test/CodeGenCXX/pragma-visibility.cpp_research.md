# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-visibility.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-visibility.cpp`
Exercises the `#pragma GCC visibility` stack across classes, explicit visibility attrs, template statics/functions, namespaces, and nested push/pop scopes. Integration role is symbol linkage visibility; risk is wrong inheritance of hidden/default visibility into templates or redeclarations.
