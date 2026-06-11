# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-instantiated.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-instantiated.cpp`
Template-instantiated TLS variable with non-constant initializer must emit the TLS object, guard, wrapper, and alias pattern correctly, with init code outside the variable’s COMDAT. Key symbols are `TLS<T>::mData`, `current()`, `_ZTH*`, and `_ZTW*`; the risk is COMDAT placement or wrapper emission breaking instantiated TLS semantics.
