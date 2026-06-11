# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-method.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-method.cpp`
Purpose: tests member function and static member declaration instantiation, overloaded methods collapsing after substitution, abstract destructors, conversions, dependent base member calls, and invalid in-class specializations. Key symbols are `X<T>`, `Overloading<T,U>`, `HasDestructor`, `Constructors`, `ConvertsTo`, `X0Base`/`X1`/`X2`/`X3`, `SameSignatureAfterInstantiation::S`, and `PR22040`; integration is method signature formation and class-member redeclaration logic.
