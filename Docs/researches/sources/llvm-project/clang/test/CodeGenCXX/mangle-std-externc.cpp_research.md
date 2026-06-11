# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-std-externc.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-std-externc.cpp`
Purpose: checks interaction between `extern "C"` classes and namespace/template mangling, plus the special `std` substitution. `NS::C` is declared inside `extern "C"` and used as a template argument to `NS::D<T>::i`; the same source is built once with `NS=std` and once with `NS=n`. Integration role: confirms that only top-level `std` gets `St` substitution. Risk: language linkage should not erase namespace identity in template names.
