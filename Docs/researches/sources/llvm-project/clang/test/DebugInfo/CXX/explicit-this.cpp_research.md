# Research: sources/llvm-project/clang/test/DebugInfo/CXX/explicit-this.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/explicit-this.cpp`
Purpose: checks debug signatures for C++23 explicit object parameters (`this Foo&& self`). Key symbol is `Foo::Bar(this Foo&& self)` and its subroutine type using an rvalue-reference to `Foo`. Integration is new language-feature support in method DI.
