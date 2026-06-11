# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/lvalue-nttp.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/lvalue-nttp.cpp`
Purpose: tests non-type template parameters that are lvalue references to globals, across `int`, `float`, and class types. Important symbols are `template<auto &V> void templ()`, explicit instantiations `templ<i>()`, `templ<f>()`, `templ<s>()`, and the differing lowered actions: direct store, `int_to_float` cast, or temporary construction plus move-assignment; dependencies are template mangling, reference NTTP semantics, and class special member calls. Integration role: confirms CIR can resolve NTTP lvalue references to concrete globals and emit type-correct mutation; risk/study note: class-valued cases are the real semantic edge because assignment is not reducible to a store.
