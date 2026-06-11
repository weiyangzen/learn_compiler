# Research: sources/llvm-project/clang/unittests/libclang/CrashTests/CMakeLists.txt

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/unittests/libclang/CrashTests/CMakeLists.txt`
Purpose: builds crash/death tests as a separate gtest executable.
Important configuration: `add_distinct_clang_unittest(libclangCrashTests ...)` is used instead of folding into the shared unit-test binary.
Integration role: isolates tests that intentionally abort or hit fatal handlers.
Risks/study notes: the `FIXME(#137855)` notes this is a workaround for an unresolved integration problem, so target topology is part of the current test contract.
