# Research: sources/llvm-project/clang/test/SemaCXX/delete-non-virtual-dtor.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/delete-non-virtual-dtor.cpp`
Purpose: focused warning test for `-Wdelete-non-virtual-dtor`, distinguishing abstract and non-abstract polymorphic classes and the controlling warning groups. Symbols are `S1`, `S2`, `f1`, `f2`; config matrix uses `DIAG1/DIAG2` and warning toggles. Integration role: pins warning gating behavior rather than core semantics; risk is warning-group plumbing regressions.
