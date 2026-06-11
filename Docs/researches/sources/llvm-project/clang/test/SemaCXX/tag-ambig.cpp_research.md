# Research: sources/llvm-project/clang/test/SemaCXX/tag-ambig.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/tag-ambig.cpp`
Purpose: ensures tag lookup ambiguity is handled correctly with typedefs, namespaces, and inner classes. Important symbols: global `typedef struct Point Point`, `NameSpace::Point`, inner `Test::Point`, and PR8151’s `A::Face` / `B::Face` with using-directives. Dependencies/integration: `expected-no-diagnostics` proves Clang resolves injected-class-name and nested-tag contexts without ambiguity errors. Risks/study notes: small but valuable for tag-name lookup corner cases.
