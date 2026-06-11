# Research: sources/llvm-project/clang/test/Modules/preprocess-unavailable.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/preprocess-unavailable.cpp`
Purpose: verifies preprocessing rejects entry into a module body whose `requires` clause is unavailable in the current language mode. Important configuration is `module a { module b { requires cplusplus11 } }` under `-std=c++98`. Integration role is enforcing feature requirements even for pragma/preprocessed module contents.
