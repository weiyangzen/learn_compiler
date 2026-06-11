# Research: sources/llvm-project/clang/test/SemaCXX/cxx-deprecated.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx-deprecated.cpp`
Purpose: validates deprecation handling for namespaces, concepts, and deleted functions under `-std=c++20`. Important symbols: deprecated namespace `N`, deprecated concept `C`, and deleted function template `b<0>()` used through `decltype`. Dependencies are C++20 attributes/concepts plus Clang’s `expected-warning` / `expected-note` matching. Integration role: ensures deprecation diagnostics appear where name lookup or template constraints use the deprecated entity, while unrelated cases such as `[[nodiscard, deprecated("")]]` remain accepted. Risk/study note: this file also checks that deleted-function diagnostics win correctly inside `decltype`, which is a separate sema path from ordinary calls.
