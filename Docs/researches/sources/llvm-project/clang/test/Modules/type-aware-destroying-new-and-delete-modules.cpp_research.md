# Research: sources/llvm-project/clang/test/Modules/type-aware-destroying-new-and-delete-modules.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/type-aware-destroying-new-and-delete-modules.cpp`
- Purpose: codegen smoke test for type-aware destroying `new`/`delete` interactions across modules in C++26 mode.
- Important symbols/configuration: includes `type_aware_destroying_new_delete.h`, calls `in_module_tests()`, and allocates/deletes `A` through `E`; also runs on default and `i686-windows` triples.
- Dependencies/integration: depends on `Inputs/PR137102`; `-emit-llvm-only` means the test is validating successful semantic/codegen pipeline rather than diagnostics.
- Risks/study notes: interesting for ABI-sensitive destruction lookup, because type-aware delete selection can vary by target and must survive module serialization.
