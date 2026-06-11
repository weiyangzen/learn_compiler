# Research: sources/llvm-project/clang/test/SemaCXX/devirtualize-vtable-marking.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/devirtualize-vtable-marking.cpp`
Purpose: regression tests for when Clang marks vtables referenced in order to devirtualize calls. Symbols are `OwnPtr<T>`, `use_vtable_for_vcall::B::m2`, and `dont_mark_qualified_vcall::B::m`; `Incomplete` types ensure destructor building matters. Integration role: guards codegen-prep decisions visible from Sema/reference marking, especially avoiding unnecessary vtable marking for qualified non-virtual calls; risk is missed or excess vtable references.
