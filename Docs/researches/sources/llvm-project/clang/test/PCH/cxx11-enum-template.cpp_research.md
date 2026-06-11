# Research: sources/llvm-project/clang/test/PCH/cxx11-enum-template.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx11-enum-template.cpp`
Purpose: regression for enum class values depending on template type `T()` surviving PCH. Important symbols are `S<T>::E::e`, instantiated as `S<int>`, `S<long>::E`, `S<double>::E`, and `S<char>`. Dependencies/integration: template instantiation of scoped-enum enumerators and constant expression conversion diagnostics. Risk/study note: double-to-int conversion failure is intentionally deferred to use.
