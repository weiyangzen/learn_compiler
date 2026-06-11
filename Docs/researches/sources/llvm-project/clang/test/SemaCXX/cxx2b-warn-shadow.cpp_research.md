# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-warn-shadow.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-warn-shadow.cpp`
- Purpose: ensures `-Wshadow-all` works correctly with deducing-`this` functions and lambdas.
- Important symbols: `GH95707::Foo` field `a` shadowed by ordinary parameters and lambda parameters; `GH163731` contrasts local-vs-field shadowing in explicit-object contexts.
- Dependencies/configuration: `-std=c++2b -Wshadow-all`.
- Integration role: warning-quality coverage so explicit-object syntax does not break normal shadow analysis.
- Risks/study notes: focus is diagnostic scope modeling, especially whether `self` changes which declarations count as enclosing context.
