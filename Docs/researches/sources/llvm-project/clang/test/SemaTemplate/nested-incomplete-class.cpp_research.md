# Research: sources/llvm-project/clang/test/SemaTemplate/nested-incomplete-class.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/nested-incomplete-class.cpp`
Positive regression showing a nested class declared inside a class template can be used as a return type before its out-of-line definition is provided. `foo<T>::bar` is forward-declared, used in `fn()`, then defined later with a constructor; dependency is straightforward template/nested-class completion. Study note: this guards against premature incomplete-type errors.
