# Research: sources/llvm-project/clang/unittests/Analysis/LifetimeSafetyTest.cpp

Source group: `group-006115-76845136860c`
Grouped report: `Docs/researches/groups/group-006115-76845136860c_research.md`

## `sources/llvm-project/clang/unittests/Analysis/LifetimeSafetyTest.cpp`
- Purpose: broad end-to-end test suite for lifetime/loan/origin analysis, including propagation, liveness, expirations, `[[clang::lifetimebound]]`, GSL owner/pointer modeling, implicit object/first-argument tracking, lambdas, and origin-flow reconstruction.
- Important symbols: `LifetimeTestRunner` builds `TestAST`, `AnalysisDeclContext`, CFG with `AddLifetime`; `LifetimeTestHelper` exposes queries like `getOriginForDecl`, `getLoansForVar`, `getLiveLoansAtPoint`, `buildOriginFlowChainInOneBlock`; custom matchers `HasLoansToImpl`, `AreLiveAtImpl`, `HasLiveLoanAtExpiryImpl`, `HasLoanToATemporary`.
- Dependencies/integration: directly exercises `LifetimeSafetyAnalysis`, its fact/origin/loan managers, live-origins analysis, and loan propagation; test code injects `POINT(...)` markers via macro to map annotations to `ProgramPoint`.
- Risks/study notes: helper uses `const_cast` to call `OriginManager::getOrCreateList`, so tests assume query-time creation is harmless; many expectations encode current analysis policy for temporaries, scope expiry, template/lifetimebound propagation, and may fail from intentional precision changes; death tests cover invalid origin-flow preconditions.
