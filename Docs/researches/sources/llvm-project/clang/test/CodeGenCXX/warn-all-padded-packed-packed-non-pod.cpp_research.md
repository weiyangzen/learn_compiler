# Research: sources/llvm-project/clang/test/CodeGenCXX/warn-all-padded-packed-packed-non-pod.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/warn-all-padded-packed-packed-non-pod.cpp`
Purpose: diagnostic regression suite for `-Wpadded`, `-Wpacked`, and `-Wpacked-non-pod`, including ABI-compat differences under `-fclang-abi-compat=15`. Important symbols are structs `S1`-`S30_use`, `expected-warning` annotations, packed/aligned attributes, bit-fields, inheritance, and non-POD protected members. Dependencies are Clang record-layout computation and warning emission timing; the terminal `f(...)` forces layout. Study note: this file is diagnostic-only, but it exposes several ABI-sensitive layout corner cases, especially around “non-POD for the purposes of layout.”
