# Research: sources/llvm-project/clang/test/SemaCXX/thread-specifier.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/thread-specifier.cpp`
Purpose: checks `__thread` initialization rules inside templates. Important symbols: `not_instantiated`, `instantiated`, `nondependent_var`, and non-literal `S`. Dependencies/integration: C++23 semantic test proving dependent `__thread T my_wrapper = T{}` errors only on instantiation and suggests `thread_local`; a nondependent `int` initialized from `T{}` is accepted because the variable type, not just initializer dependence, matters. Risks/study notes: good example of template instantiation timing for storage-duration rules.
