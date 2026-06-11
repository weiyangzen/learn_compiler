# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-available-externally.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-available-externally.cpp`
Purpose: stress-test Clang’s Itanium vtable emission/linkage decisions, especially `available_externally` vs `external` vs `linkonce_odr` vs strong definitions under `-O2` and `-fforce-emit-vtables`. Important symbols are the many `Test*` namespaces, `typeid`, key-function patterns, inline/out-of-line virtuals, visibility attributes, destructors, and template cases; checks target `_ZTV*`, `_ZTI*`, `_ZTS*`, and selected emitted methods/destructors. Dependencies are Clang CodeGen, Itanium ABI rules, `FileCheck`, and `typeinfo`; integration role is broad regression coverage for opportunistic vtable emission and forced emission. Main risk/study point: subtle changes in “key function” detection, inline emission, hidden visibility, destructor slot requirements, or template instantiation policy can flip linkage kinds and silently break many ABI assumptions.
