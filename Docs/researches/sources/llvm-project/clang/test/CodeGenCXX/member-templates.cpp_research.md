# Research: sources/llvm-project/clang/test/CodeGenCXX/member-templates.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-templates.cpp`
Tests member template constructors and explicit instantiation emission, especially that `template B::B(int);` yields both `C1` and `C2` weak ODR ctor variants. `C<T>::f` adds a simple templated member-function body to ensure normal template method instantiation also works; integration role is constructor-template emission and mangling stability.
