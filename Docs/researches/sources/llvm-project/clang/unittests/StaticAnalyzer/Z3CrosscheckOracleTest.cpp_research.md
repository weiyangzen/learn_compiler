# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/Z3CrosscheckOracleTest.cpp

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/Z3CrosscheckOracleTest.cpp`
- Purpose: unit-tests decision heuristics in `Z3CrosscheckOracle`, independent of solver execution, by feeding synthetic `Z3Result` values.
- Important symbols/config: aliases `Z3Result`, `Z3Decision`, `AcceptReport`/`RejectReport`/`RejectEQClass`, literal helpers `_ms` and `_step`, and two `AnalyzerOptions` fixtures: `DefaultOpts` and `LimitedOpts`.
- Dependencies/integration: directly includes `Z3CrosscheckVisitor.h` and populates `AnalyzerOptions` from `AnalyzerOptions.def`, then calls `interpretQueryResult`.
- Coverage: first-SAT acceptance, repeated UNSAT rejection, timeout handling, eqclass cutoffs on total time, per-query timeouts, and resource-limit thresholds; also explicitly demonstrates pathological behavior of the default configuration.
- Risks/study notes: test semantics are tied to documented default thresholds and assert them up front, so any option-default change must update both code and expectations here.
