# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-aligned-allocation.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-aligned-allocation.cpp`
Purpose: broad C++17 aligned allocation/deallocation coverage across global, class-specific, placement, variadic, sized, array, and MS ABI cases. Important symbols are overaligned classes `A`..`G`, placement tag `Q`, `UNALIGNED` mode, and `CHECK` variants asserting aligned `new`/`delete` manglings and whether cookies/sizes are passed. Risk: extremely ABI-sensitive; array cookie handling, matching placement delete, and aligned overload preference are common regression points.
