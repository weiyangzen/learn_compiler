# Research: sources/llvm-project/clang/test/DebugInfo/CXX/context.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/context.cpp`
Purpose: regression that member variables do not leak into unrelated function context debug metadata. Key symbols are `locale::_M_add_reference`, `ios_base`, nested `Init`, and static `__ioinit`; `CHECK-NOT: _M_ios_locale` is the core assertion. Integration is context scoping in DI.
