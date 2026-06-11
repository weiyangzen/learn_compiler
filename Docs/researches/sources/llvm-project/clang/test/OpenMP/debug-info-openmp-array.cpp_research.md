# Research: sources/llvm-project/clang/test/OpenMP/debug-info-openmp-array.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/debug-info-openmp-array.cpp`
Purpose: debug-info regression for an OpenMP `parallel for` over a variable-length array. Important symbols are `f(int m)`, local VLA `int cen[m]`, and the outlined debug/non-debug helper pair. Dependencies are VLA lowering (`llvm.stacksave`/`stackrestore`), OpenMP loop outlining, and detailed `#dbg_declare` coverage for VLA extent and array pointer. Integration role: ensures both the original function and outlined region preserve useful debug variables for the VLA extent, loop induction, bounds captures, and array base. Risk/study note: VLA plus OpenMP outlining creates multiple layers of indirection; this test protects against losing either the extent metadata or the array variable identity.
