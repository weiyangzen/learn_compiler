# Research: sources/llvm-project/clang/unittests/Tooling/StencilTest.cpp

Source group: `group-006130-ce1a87466666`
Grouped report: `Docs/researches/groups/group-006130-ce1a87466666_research.md`

## `sources/llvm-project/clang/unittests/Tooling/StencilTest.cpp`
- Purpose: exercises transformer `Stencil` combinators for generating rewrite text from matcher bindings.
- Important symbols/configuration: TU builder helpers `wrapSnippet()` and `matchStmt()`; `StencilTest::testError()` and `testUnboundNodeError()` verify failure paths; combinators under test include `cat`, `node`, `statement`, `ifBound`, `selectBound`, `expression`, `deref`, `addressOf`, `maybeDeref`, `maybeAddressOf`, `access`, `describe`, `run`, and `dPrint`. The final block checks `toString()` renderings for stencil debugging/inspection.
- Dependencies: `Transformer/Stencil.h`, AST matchers, `Tooling.h`, `FixIt.h`, LLVM error/testing helpers, gmock/gtest.
- Integration role: this is the semantic contract for transformer text templates, including binding lookup, macro-aware node text extraction, smart-pointer-sensitive access synthesis, and human-readable stencil descriptions.
- Risks: evaluation failures are intentionally structured but easy to trigger with unbound nodes or invalid macro ranges; `selectBound` chooses first matching bound ID, so case ordering matters; stringified forms are debug-facing and brittle if combinator printing changes.
- Study notes: read alongside `SourceCodeBuildersTest.cpp` because many stencil operators delegate to the same expression-shaping logic. The macro-range success/failure tests are especially relevant for safe rewrite generation.
