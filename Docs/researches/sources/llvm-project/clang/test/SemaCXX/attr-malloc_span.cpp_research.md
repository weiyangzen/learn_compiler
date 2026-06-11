# Research: sources/llvm-project/clang/test/SemaCXX/attr-malloc_span.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-malloc_span.cpp`
Purpose: semantic test for `malloc_span`, which only applies to functions returning span-like two-field structs. Important symbols are `span_with_static`, `DataMemberSpan`, `MemberFuncSpan`, `Pair<...>`, `GoodSpan`/`BadSpan`, trailing-return-type templates, and inherited types `ChildSpan` / `VirtualBaseSpan`. Integration role is structural return-type analysis for attributes; study note: base classes immediately disqualify span-ness.
