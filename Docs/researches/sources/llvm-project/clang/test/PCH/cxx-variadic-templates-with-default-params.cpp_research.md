# Research: sources/llvm-project/clang/test/PCH/cxx-variadic-templates-with-default-params.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-variadic-templates-with-default-params.cpp`
Purpose: regression that default template arguments before a parameter pack survive PCH. Important symbols are forward declaration and definition of `dummy<unsigned T=123, unsigned... U>`, then `dummy<> x;`. Dependencies/integration: variadic template parameter default serialization. Risk/study note: historically easy to drop defaults preceding packs.
