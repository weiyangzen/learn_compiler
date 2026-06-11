# Research: sources/llvm-project/clang/test/PCH/cxx-attrs-packexpansion.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-attrs-packexpansion.cpp`
Purpose: regression for pack expansion inside `alignas(Types...)` surviving PCH. Important symbol is `template<typename T, typename... Types> struct static_variant { alignas(Types...) T storage[10]; };` and later instantiations with empty packs. Dependencies/integration: attribute pack expansion in templates and AST serialization. Risk/study note: empty pack behavior is often a corner case.
