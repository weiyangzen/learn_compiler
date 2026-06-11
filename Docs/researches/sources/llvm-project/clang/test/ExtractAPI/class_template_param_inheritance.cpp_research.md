# Research: sources/llvm-project/clang/test/ExtractAPI/class_template_param_inheritance.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/class_template_param_inheritance.cpp`
Tests ExtractAPI inheritance relationships when a class template derives from its template parameter (`public T`). The notable output is an `inheritsFrom` relationship whose target is a fallback textual generic parameter rather than a concrete named type.
