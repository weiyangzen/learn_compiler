# Research: sources/llvm-project/clang/test/Modules/string_names.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/string_names.cpp`
Purpose: regression that module names may be strings with slashes and still participate in decluse and preprocessing. Important configuration is `-fmodule-name="my/module-a"` and the expected decluse failure when directly including `b.h`. Integration role is path-like module name support.
