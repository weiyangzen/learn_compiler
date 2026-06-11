# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vtable-template-instantiation.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vtable-template-instantiation.cpp`
Template-class counterpart to `vtable-external.cpp`, testing implicit instantiation, explicit instantiation, and `extern template` for `CTemplate<void>` across optimization levels and platforms. It is important binary/debug integration coverage because vtable linkage class (`linkonce_odr`, `weak_odr`, `external`, `available_externally`) must match whether the synthetic `__clang_vtable` debug member exists.
