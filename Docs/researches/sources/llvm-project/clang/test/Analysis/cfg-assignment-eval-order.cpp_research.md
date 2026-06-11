# Research: sources/llvm-project/clang/test/Analysis/cfg-assignment-eval-order.cpp

Source group: `group-005037-9ce4c615527d`
Grouped report: `Docs/researches/groups/group-005037-9ce4c615527d_research.md`

## `sources/llvm-project/clang/test/Analysis/cfg-assignment-eval-order.cpp`
Purpose: CFG dump regression for C++17 assignment evaluation order and temporary destructor order. Important symbols are `Map::operator[]`, `Map::operator=`, `getLHS(B()) = getRHS(C())`, and `FileCheck` expectations on statement numbering. Integration role: guards CFG construction, not analyzer semantics, especially right-hand-side evaluation before assignment and destructor sequencing of temporaries. Risks/study notes: fragile by design because even numbering/order changes can break the test.
