# Research: sources/llvm-project/clang/test/Index/in-class-init.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/in-class-init.cpp`
Tiny C++11 regression verifying that a field with an in-class initializer is loaded and ranged correctly. The only symbol is `S::field = 2`; the run uses `-test-load-source all -std=c++11` and checks the `FieldDecl` extent includes the initializer. Risk is low but extent-sensitive.
