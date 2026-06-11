# Research: sources/llvm-project/clang/test/Profile/cxx-indirect-call.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-indirect-call.cpp`
Purpose: C++ analogue of indirect-call value profiling, but through an `invoke` inside `try`/`catch`. Important symbols are global `foo`, `main`, and `__llvm_profile_instrument_target` inserted before `invoke void [[REG1]]()`. Integration role: confirms EH paths do not suppress indirect-call value profiling. Study note: this covers `invoke` rather than plain `call`.
