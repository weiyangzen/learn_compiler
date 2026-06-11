# Research: sources/llvm-project/clang/unittests/AST/DeclMatcher.h

Source group: `group-006105-e3ee82c7a4a7`
Grouped report: `Docs/researches/groups/group-006105-e3ee82c7a4a7_research.md`

## `sources/llvm-project/clang/unittests/AST/DeclMatcher.h`
- Purpose: small AST unittest support header for selecting first/last matched declarations and counting matches under a root declaration.
- Important symbols: `DeclMatcherKind`, template `DeclMatcher<NodeType, MatcherKind>`, aliases `LastDeclMatcher` / `FirstDeclMatcher`, and `DeclCounterWithPredicate`.
- Behavior: matcher callbacks bind to the empty ID `""`; `DeclMatcher::match()` runs a `MatchFinder` over `D->getASTContext()` and returns the stored node, asserting one was found.
- Dependencies/integration: used by importer tests and likely other unit tests to avoid repeated matcher boilerplate.
- Risks/study notes: state is stored on the callback object, so reuse across multiple `match()` calls without resetting would retain prior results; the visible code assumes one-shot use per helper instance.
