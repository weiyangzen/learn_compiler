# Research: sources/llvm-project/clang/test/SemaTemplate/ms-lookup-template-base-classes.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-lookup-template-base-classes.cpp`
Comprehensive regression file for Microsoft unqualified lookup into dependent base classes across methods, static methods, default arguments, friends, locals, lambdas, type lookup, and partial specializations. Important symbols are repeated `A<T>` / `B<T>` patterns, plus namespaces like `PR16014`, `typedef_in_base`, `template_in_base`, and `UseUnqualifiedTypeNames`; dependency is `-fms-compatibility`. Integration role is a major compatibility contract for Clang’s MSVC mode; risks are lookup ambiguity, wrong typo correction, and warning/error balance.
