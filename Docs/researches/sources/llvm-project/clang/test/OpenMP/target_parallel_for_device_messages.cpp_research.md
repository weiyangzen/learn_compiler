# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_device_messages.cpp

Source group: `group-005933-4f940ce8a434`
Grouped report: `Docs/researches/groups/group-005933-4f940ce8a434_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_device_messages.cpp`
- Purpose: diagnostics test for `device(...)` clause parsing and value constraints.
- Important symbols/config: helpers `foo`, `foobool`, forward `S1`, locals `i/z`, and cases for missing syntax, non-integral expressions, duplicates, invalid identifiers, and allowed sentinel values `-1` (`omp_initial_device`) and `-2` (`omp_invalid_device`).
- Dependencies: OpenMP 5.2 mode on macOS triple, verify mode, and clause semantic rules for device numbers.
- Integration role: codifies accepted device-expression forms and diagnostic wording for invalid device selection.
- Risks/study notes: sentinel constants are an important subtlety; unsigned wraparound case `-10u` is intentionally accepted as an integral expression path test.
