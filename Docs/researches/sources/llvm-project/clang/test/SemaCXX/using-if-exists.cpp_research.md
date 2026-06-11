# Research: sources/llvm-project/clang/test/SemaCXX/using-if-exists.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-if-exists.cpp`
- Purpose: tests `__attribute__((using_if_exists))`, which allows unresolved using-declarations to persist until used.
- Important symbols/config: macro `UIE`; sections for basic unresolved use, redeclaration conflicts, dependent bases, pack expansions, nested scopes, and invalid attribute appertainment.
- Dependencies/integration: custom attribute handling woven into using-decl lookup, deferred resolution, template instantiation, and conflict diagnostics.
- Risks/study notes: the attribute does not silently invent missing names; use sites must still error on unresolved using-decls. Conflict handling in packs and dependent contexts is a major edge area.
