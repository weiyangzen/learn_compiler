# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-in-static-sized-array.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-in-static-sized-array.cpp`
Purpose: companion to the earlier array warning file, but run with `-Wno-unsafe-buffer-usage-in-static-sized-array` and expecting no diagnostics. It repeats the same array, indexing, string, multidimensional, and constexpr cases to prove the flag suppresses those warnings uniformly. Integration role is option gating for the static-sized-array subset of unsafe-buffer diagnostics. Study note: this is effectively a negative-control mirror of `warn-unsafe-buffer-usage-array.cpp`.
