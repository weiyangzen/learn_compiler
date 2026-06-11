# Research: sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-uninstantiated.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dependent-noexcept-uninstantiated.cpp`
Purpose: no-diagnostics test for dependent `noexcept` on member templates whose addresses are taken after specialization. Symbols are `C<T>::f0/f1` and member pointers `tmp0/tmp1`; C++17 mode. Integration role: ensures function type formation with `noexcept` and member pointers works without spurious instantiation; risk is signature mismatch when substituting aliases.
