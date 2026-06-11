# Research: sources/llvm-project/clang/test/FixIt/fixit-c++17.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-c++17.cpp`
Regression suite for fold-expression fix-its in C++17. Each bad fold expression expects insertion of parentheses around the non-pack operand expression so the resulting fold becomes syntactically valid. Study note: this is a narrowly scoped parser-correction test for one new grammar feature.
