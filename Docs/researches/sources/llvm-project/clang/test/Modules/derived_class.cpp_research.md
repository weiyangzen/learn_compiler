# Research: sources/llvm-project/clang/test/Modules/derived_class.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/derived_class.cpp`
Purpose: verifies an exported template function can use inherited members/enums/statics from a non-exported included base template. Dependencies: `bar.h`, exported `foo<T>()`. Role: reachability and template instantiation regression for derived classes. Risk: hidden base API must still be reachable through the exported template definition.
