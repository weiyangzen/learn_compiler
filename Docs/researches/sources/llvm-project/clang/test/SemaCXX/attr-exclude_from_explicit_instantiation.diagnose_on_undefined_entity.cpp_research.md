# Research: sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.diagnose_on_undefined_entity.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-exclude_from_explicit_instantiation.diagnose_on_undefined_entity.cpp`
Purpose: warns when excluded template members lack definitions yet are implicitly instantiated due to use, despite an `extern template` declaration. Important symbols are `Foo<T>` members and nested class `nested`. Integration role is interaction between `exclude_from_explicit_instantiation`, implicit instantiation, and undefined-template diagnostics.
