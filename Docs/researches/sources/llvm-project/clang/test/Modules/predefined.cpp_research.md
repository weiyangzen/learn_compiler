# Research: sources/llvm-project/clang/test/Modules/predefined.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/predefined.cpp`
Purpose: regression for predefined identifier `__func__` inside an exported template function body, with Microsoft-extension warning surfaced on instantiation from an importing TU. Important symbol is `template <typename T> void f() { char a[] = __func__; }`. Integration role is storing/replaying extension diagnostics through module import, both full and reduced BMI.
