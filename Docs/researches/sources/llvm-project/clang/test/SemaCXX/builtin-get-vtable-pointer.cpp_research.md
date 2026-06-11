# Research: sources/llvm-project/clang/test/SemaCXX/builtin-get-vtable-pointer.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-get-vtable-pointer.cpp`
Purpose: negative and positive Sema coverage for `__builtin_get_vtable_pointer` in C++20. Important symbols: `Polymorphic`/`NonPolymorphic`, templated `Foo`, `Bar<T>::SubType`, `getThing`, `IncompleteTemplate`, and array / overloaded-function cases. Dependencies/config: `%clang_cc1 -fsyntax-only -verify -std=c++2a`. Integration role: locks the builtin’s requirements for pointer-ness, complete type, and polymorphism, including template instantiation diagnostics. Risks/study notes: stacked `expected-error` lines make this sensitive to diagnostic wording and instantiation order.
