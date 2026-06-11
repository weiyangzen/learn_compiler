# Research: sources/llvm-project/clang/test/OpenMP/constexpr_partial_array.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/constexpr_partial_array.cpp`
Purpose: Windows/MSVC-targeted regression for partial zero-initialized `static constexpr` arrays. Important symbols are global `char a`, local `static constexpr bool c[27]{1};`, and function `b()` indexing `c[a]`. Dependencies are constant emission on the MSVC ABI path and OpenMP-enabled compilation. Integration role: checks that the array is materialized as a compact constant with the first byte set and remaining bytes zeroed. Study note: although in the OpenMP test tree, this is mainly a constant-data layout regression under an OpenMP compile.
