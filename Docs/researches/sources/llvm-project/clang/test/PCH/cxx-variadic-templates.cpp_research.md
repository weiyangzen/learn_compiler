# Research: sources/llvm-project/clang/test/PCH/cxx-variadic-templates.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-variadic-templates.cpp`
Purpose: PCH test for variadic templates, template-template packs, and nondependent parameter packs. Important symbols are `shared_ptr::allocate_shared`, `outer<int,int>::inner<...>`, `take_nondependent_pack`, and `take_nondependent_pack_2`. Dependencies/integration: variadic template ASTs, pack expansion in type and non-type positions, and codegen/ast-dump round-trip. Risk/study note: nondependent packs are a common serialization edge case.
