# Research: sources/llvm-project/clang/test/OpenMP/target_simd_device_messages.cpp

Source group: `group-005941-128ad54c7481`
Grouped report: `Docs/researches/groups/group-005941-128ad54c7481_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_device_messages.cpp`
Purpose: negative diagnostics for the `device` clause under OpenMP 5.2. The file checks parsing, integral-type enforcement, duplicate `device` clauses, incomplete-type misuse, and allowed sentinel values `-1` (`omp_initial_device`) and `-2` (`omp_invalid_device`); integration role is sema validation of target-device selection on `target simd`, with risk limited to spec wording or value-range policy changes.
