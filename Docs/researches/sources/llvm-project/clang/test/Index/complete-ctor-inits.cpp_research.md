# Research: sources/llvm-project/clang/test/Index/complete-ctor-inits.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-ctor-inits.cpp`
Purpose: constructor-initializer-list completion test covering base initializers, virtual bases, fields already initialized, and a malformed colon in a non-constructor template member. Study note: it verifies candidate suppression after prior initializers and includes a target-specific case (`i386-apple-darwin`) for layout-dependent behavior.
