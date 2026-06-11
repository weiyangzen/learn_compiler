# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/LoopUnrolling.cpp

Source group: `group-005003-62a91300f088`
Grouped report: `Docs/researches/groups/group-005003-62a91300f088_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/LoopUnrolling.cpp`
- Purpose: decides when loops are safe/worth fully unrolling and tracks loop nesting/unrolled status in program state.
- Important symbols/config:
  - `LoopState` encodes `Normal` vs `Unrolled`, loop stmt, location context, and `maxStep`.
  - Program-state trait: `REGISTER_LIST_WITH_PROGRAMSTATE(LoopStack, LoopState)`.
  - Decision helpers: `shouldCompletelyUnroll`, `isPossiblyEscaped`, `madeNewBranch`, `updateLoopStack`, `isUnrolledState`, `processLoopEnd`.
  - Hard cap: `MAXIMUM_STEP_UNROLLED = 128`.
  - AST matchers define the accepted “simple loop” shape (`forLoopMatcher`, `simpleCondition`, suspicious-body matchers).
- Dependencies:
  - ASTMatchers heavily drive loop-shape recognition.
  - Uses `ExplodedNode` history to detect counter escaping before declaration and to detect branches during supposedly straight-line unrolling.
- Integration role:
  - Supplies analyzer loop policy via program state rather than CFG metadata, letting path-sensitive execution know whether the current loop should be treated as fully unrolled.
  - Nested-loop step multiplication limits total explored iterations.
- Risks:
  - Heuristic only recognizes simple counted `for` loops; other safe loops remain unoptimized.
  - Escape analysis is path-history-based and conservative, but could still miss mutation patterns not covered by the matchers.
  - `madeNewBranch()` can downgrade an unrolled loop after branching appears, indicating fragile interaction between control-flow shape and unrolling assumptions.
- Study notes:
  - The core acceptance test is: simple integer counter loop + constant-evaluable bound + no suspicious body effects + non-escaped counter.
  - The program-state loop stack tracks lexical nesting indirectly; the file notes that `LocationContext` would be a better long-term home.
