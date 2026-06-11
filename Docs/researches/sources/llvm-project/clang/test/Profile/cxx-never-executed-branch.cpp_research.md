# Research: sources/llvm-project/clang/test/Profile/cxx-never-executed-branch.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-never-executed-branch.cpp`
Purpose: ensures Clang does not emit `llvm.expect` when a profiled branch was never executed, but still may emit it for profiled code that exists. Important symbols are `is_in_profile` and `is_not_in_profile`, both using `[[likely]]`; only the second should get `llvm.expect`. Integration role: combines source likelihood hints with PGO data quality. Study note: this distinguishes “branch had zero count in profile” from “function absent from profile”.
