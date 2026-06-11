# Research: sources/llvm-project/clang/test/SemaCXX/qualified-member-enum.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/qualified-member-enum.cpp`
Tiny no-diagnostics crash test ensuring qualified lookup of an anonymous enum member through a temporary object (`A().A::LABEL`) is accepted. The only relevant symbol is `A::LABEL`. Integration role is parser/Sema robustness around qualified members on prvalues; study note is that its value is in non-crash coverage rather than breadth.
