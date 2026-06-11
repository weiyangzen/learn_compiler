# Research: sources/llvm-project/clang/test/SemaCXX/ms-property-new.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-property-new.cpp`
- `Purpose / integration`: Ensures property expressions can participate as placement arguments to `new`, and that AST printing / PCH preserve the lowered form.
- `Key points`: `S::x`, `S::y[]`, and templated `TS<T>::t/r[]` are used in `new (prop) S`; `FileCheck` validates pretty-printed output. Integration role is property expression lowering in a context that is syntactically delicate.
