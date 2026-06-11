# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-id-2.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-id-2.cpp`
Short test for using explicit and incomplete class-template specializations as base classes or conversion targets. `N::A<int>` is a complete specialization and works, while `N::A<float>` is only forward-declared and therefore rejected as a base class for `C2`. Integration role is completeness checking on class-template-ids.
