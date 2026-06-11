# Research: sources/llvm-project/clang/test/SemaCXX/pr25181-crash-on-invalid.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pr25181-crash-on-invalid.cpp`
Template regression for shadowed template parameters and an invalid nested-name specifier `Foo<T>::method` inside the class template definition. Purpose is stable diagnostics without crashing. Integration is parser/Sema recovery around template member definitions.
