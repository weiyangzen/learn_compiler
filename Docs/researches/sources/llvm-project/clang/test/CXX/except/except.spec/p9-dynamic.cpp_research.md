# Research: sources/llvm-project/clang/test/CXX/except/except.spec/p9-dynamic.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/p9-dynamic.cpp`
- CodeGen test for dynamic exception specs lowering to landing pads, filters, and unexpected/terminate paths. `throw(int)` should use a type filter plus `__cxa_call_unexpected`; `throw()` changes behavior pre/post C++17.
- Key symbols are `target`, `target2`, and external `external()`, with `CHECK-PRE17` vs `CHECK-17` branches. Integration is ABI-sensitive EH lowering, so this file matters for backend-visible semantics.
