# Research: sources/llvm-project/clang/test/Index/index-template-template-param.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-template-template-param.cpp`
Very small template-template-parameter default-argument test in Objective-C++ mode. `Template2` defaults its template-template parameter to `Template1`, and indexing should emit a reference to `Template1`. The language mode `-x objective-c++` is the notable configuration detail.
