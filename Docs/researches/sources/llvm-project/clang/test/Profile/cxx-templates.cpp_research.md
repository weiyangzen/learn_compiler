# Research: sources/llvm-project/clang/test/Profile/cxx-templates.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-templates.cpp`
Purpose: ensures each template instantiation gets its own profile counters and profile-use weights. Important symbols are `loop<0>` and `loop<100>` with separate `__profc__Z4loopILj0EEvv` and `__profc__Z4loopILj100EEvv`. Integration role: proves profiling keys off instantiated mangled names, not template source alone. Study note: the differing branch weights are a clean demonstration of per-instantiation profile identity.
