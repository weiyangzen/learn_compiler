# Research: sources/llvm-project/clang/test/CodeCompletion/tag.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/tag.cpp`
Purpose: C++ tag completion regression across classes, namespaces, template declarations, and using-declarations. Important symbols include `X`, `Y`, `N::Z`, `M::A`, and local namespace reopening; study note is the duplicated `Y` is explicitly documented as an existing annoyance, so the test preserves current behavior as well as useful qualified namespace entries.
