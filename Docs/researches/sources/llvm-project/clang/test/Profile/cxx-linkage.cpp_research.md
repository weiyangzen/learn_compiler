# Research: sources/llvm-project/clang/test/Profile/cxx-linkage.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/cxx-linkage.cpp`
Purpose: checks expected linkage of profiling symbols for ordinary, weak, `main`, and inline C++ functions. Important symbols are `foo`, `foo_weak`, `foo_inline`, and corresponding `__profc__*`/`__profd__*` with `private`, `weak hidden`, and `linkonce_odr hidden` linkage. Integration role: C++ counterpart to the C linkage test, with mangled names and ODR inline behavior. Study note: target-dependent linkage details are normalized here for Darwin.
