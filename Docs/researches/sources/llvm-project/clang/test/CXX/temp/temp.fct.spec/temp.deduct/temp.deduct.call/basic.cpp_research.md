# Research: sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/basic.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/basic.cpp`
Purpose: baseline call-deduction rules for pointers, cv-qualification, and failed deduction through conversions. `f0`, `f1`, and `f2` plus `test3::func` show that deduction compares parameter/argument types directly and ignores user-defined conversions when forming template arguments.
