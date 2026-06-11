# Research: sources/llvm-project/clang/test/Index/print-type-cxx11.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-type-cxx11.cpp`
Purpose: confirm libclang prints C++11 ref-qualifiers on member function types. The class provides both lvalue- and rvalue-qualified overloads of `f`.

Important symbols/configuration: `void f() & {};` and `void f() && {};`, `-std=c++11`, and expected `lvalue-ref-qualifier` / `rvalue-ref-qualifier` markers. Dependencies are C++11 function type modeling in libclang. Risk is low but these qualifiers are easy to drop in formatted type output.

Study notes: both methods share the same name/signature shape, so the ref-qualifier is the distinguishing type feature under test.
