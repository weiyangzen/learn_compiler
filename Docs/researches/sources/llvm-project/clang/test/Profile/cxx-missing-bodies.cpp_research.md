# Research: sources/llvm-project/clang/test/Profile/cxx-missing-bodies.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-missing-bodies.cpp`
Purpose: regression test that PGO use does not crash when profile data names functions whose bodies are absent in the current TU, especially destructor variants on Windows. Important checks are `GEN-NOT` against deleting/complete destructor profile names and a successful `-fprofile-instrument-use` compile. Integration role: robustness test for profile lookup against partial class definitions. Study note: no IR content is asserted during use; “does not crash” is the main contract.
