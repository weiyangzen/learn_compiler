# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety.cpp

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety.cpp`
Exercises `-Wlifetime-safety` in function-local mode and TU-analysis mode (`-flifetime-safety-inference`, `-fexperimental-lifetime-safety-tu-analysis`), plus an exceptions-enabled run. The core model is `[[gsl::Owner]] MyObj` / `MyTrivialObj`, `[[gsl::Pointer]] View`, and extensive `[[clang::lifetimebound]]` propagation through functions, ctors, conversion ops, iterators, pointer layers, lambdas, `new` / `delete`, placement new, range-for, callable wrappers, and field-origin tracking. Integration-wise this is a broad regression suite for Clang’s origin/loan analysis; risks are explicitly documented via many `FIXME` false positives / false negatives, especially around double pointers, `make_unique`, structured bindings, user-defined copy behavior, placement-new overwrites, and lambda/callable inner-origin tracking.
