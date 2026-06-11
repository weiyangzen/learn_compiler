# Research: sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-class-scope.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-class-specialization-class-scope.cpp`
MS extensions regression for explicit specialization of member class templates inside class scope. `A::X<T>` and `B<T>::X<U>` are specialized after/ before instantiation, with checks for incomplete nested types, redefinition, and template-parameter-dependent specialization syntax; dependency is `-fms-extensions` with optional delayed parsing. Integration role is compatibility behavior specific to Microsoft mode; risk is high because standard C++ rejects many of these forms.
