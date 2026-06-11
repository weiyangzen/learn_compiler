# Research: sources/llvm-project/clang/test/CXX/special/class.copy/p15-inclass.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/special/class.copy/p15-inclass.cpp`
Purpose: LLVM IR check that implicit copy/move constructors for a class with in-class initializer `int a = 17;` copy from the source object rather than re-running the initializer. `check_copy` and `check_move` both inspect generated constructors. Integration/risk: codegen correctness for in-class initializers in synthesized special members.
