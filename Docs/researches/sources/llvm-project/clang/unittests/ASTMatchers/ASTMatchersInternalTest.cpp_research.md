# Research: sources/llvm-project/clang/unittests/ASTMatchers/ASTMatchersInternalTest.cpp

Source group: `group-006107-593f2d849787`
Grouped report: `Docs/researches/groups/group-006107-593f2d849787_research.md`

## `sources/llvm-project/clang/unittests/ASTMatchers/ASTMatchersInternalTest.cpp`
Purpose: internal matcher-framework coverage for matcher construction, traversal-kind propagation, callback lifecycle hooks, profiling, and source-location predicates.

Important symbols/configuration:
- Death tests:
  - `recordDecl(hasName(""))`
  - `recordDecl(matchesName(""))`
  These assert debug-time validation for empty patterns.
- Custom matcher macros under test:
  - `AST_MATCHER_P(Decl, just, ...)`
  - `AST_POLYMORPHIC_MATCHER_P(polymorphicHas, ... Decl, Stmt ...)`
- `MatchFinder` behaviors exercised:
  - profiling via `MatchFinderOptions::CheckProfiling`
  - callback hooks `onStartOfTranslationUnit()` / `onEndOfTranslationUnit()`
  - per-callback traversal checks via `getCheckTraversalKind()`
- `DynTypedMatcher` tests verify `withTraversalKind()` and nested traversal override semantics.

Dependencies:
- `ASTMatchersTest.h` helper harness (`matches`, `notMatches`, `matchAndVerifyResultTrue/False`).
- `clang/ASTMatchers/ASTMatchFinder.h`, `ASTMatchers.h`, tooling.
- LLVM host/triple/support headers.
- Windows is explicitly excluded for path-based source-location tests.

Integration role:
- Validates matcher API invariants rather than specific AST semantics.
- Ensures callbacks and traversal policies behave consistently whether run through `runToolOnCode()` or `matchAST(ASTContext)`.
- File-location predicates tested:
  - `isExpansionInMainFile`
  - `isExpansionInSystemHeader`
  - `isExpansionInFileMatching`

Risks:
- Some crash/backtrace tests are compiled out with `#if 0`; they document intended diagnostics but provide no active coverage here.
- Path-sensitive tests are non-portable and excluded on `_WIN32`.
- Several tests depend on implicit AST nodes existing or being suppressed under specific traversal kinds, so matcher traversal defaults are a regression hotspot.

Study notes:
- Good file for learning matcher plumbing rather than AST structure.
- The `AddMatcherOverloadsHonorTraversalKind` test is especially important: it proves traversal policy can be enforced at callback level even when the matcher itself is otherwise generic.
