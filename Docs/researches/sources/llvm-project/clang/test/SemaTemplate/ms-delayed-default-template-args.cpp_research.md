# Research: sources/llvm-project/clang/test/SemaTemplate/ms-delayed-default-template-args.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-delayed-default-template-args.cpp`
Tests Microsoft-style delayed lookup of default template arguments referencing types declared later. Positive cases include namespace/class-scope `Baz`, while negative cases intentionally remain rejected (`Bar<Weber>`, `ns::Bar` before namespace declaration, undeclared NTTP types/args). Integration role is very specific compatibility coverage for `-fms-compatibility`; risk is lookup timing changes.
