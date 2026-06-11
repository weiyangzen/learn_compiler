# Research: sources/llvm-project/clang/unittests/Tooling/Syntax/TokensTest.cpp

Source group: `group-006131-f20586dca297`
Grouped report: `Docs/researches/groups/group-006131-f20586dca297_research.md`

## `sources/llvm-project/clang/unittests/Tooling/Syntax/TokensTest.cpp`
- Purpose: comprehensive tests for `syntax::TokenCollector`, `TokenBuffer`, raw tokenization, macro-expansion mapping, file/range mapping, and helper queries over spelled vs expanded tokens.
- Important symbols: matcher helpers (`SameRange`, `Kind`, `HasText`, `RangeIs`, `IsExpansion`), `TokenCollectorTest`, `recordTokens()`, `collectAndDump()`, `tokenize()`, `findExpanded()`, `findSpelled()`, and `TokenBufferTest`.
- Dependencies: directly drives frontend setup with `createInvocation`, `CompilerInstance`, `ASTFrontendAction`, `TokenCollector`, in-memory VFS, diagnostics, and extensive GoogleMock matchers.
- Integration role: this is the test spec for token provenance and macro mapping, which the syntax-tree layer depends on for exact source recovery and editable ranges.
- Risks/limitations visible here: many assertions depend on exact dump strings and token ordering; macro mapping semantics are intentionally partial in places (`FIXME` around arguments/digraphs/UCN); some tests permit parse errors (`AllowErrors`) to inspect token streams under invalid code or modules.
- Study notes: the most important conceptual split is `spelledTokens()` vs `expandedTokens()`. The tests around `spelledForExpanded()`, `expandedForSpelled()`, `expansionStartingAt()`, and empty mappings explain the hard cases better than comments elsewhere likely would.
