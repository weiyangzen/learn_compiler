# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenPGO.h

Source group: `group-004889-868484fc6cf3`
Grouped report: `Docs/researches/groups/group-004889-868484fc6cf3_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenPGO.h`
- Purpose: declares per-function PGO state container `CodeGenPGO`, wrapping region counter metadata, loaded profile counts, MC/DC state, current-region tracking, and instrumentation helpers.
- Important symbols/configuration: key fields are `FuncName`, `FuncNameVar`, `NumValueSites`, `NumRegionCounters`, `FunctionHash`, `RegionCounterMap`, `StmtCountMap`, `ProfRecord`, `RegionMCDCState`, `RegionCounts`, and `CurrentRegionCount`. Public APIs split between setup (`assignRegionCounters`, `emitEmptyCounterMapping`), runtime instrumentation (`emitCounterSetOrIncrement`, value profiling, MC/DC emitters), and query/state helpers (`getStmtCount`, `getRegionCount`, `isMCDCDecisionExpr`, `hasSkipCounter`).
- Dependencies: directly includes `CGBuilder`, `CodeGenModule`, `CodeGenTypes`, `MCDCState`, and LLVM profile reader APIs. It also depends on `CounterPair` from `CodeGenModule.h`.
- Integration role: this is the thin state machine used by `CodeGenFunction` during emission. It translates between AST statements/expressions and profiler-facing IDs/counts/bitmaps while hiding the reader/intrinsic details from the rest of CodeGen.
- Risks: `getRegionCount()` indexes `RegionCounts` via `(*RegionCounterMap)[S]`, which inserts default entries if absent; that is intentional here but easy to misuse. Several “do nothing” methods (`markStmtAsUsed`, `verifyCounterMap`) indicate interface compatibility with other coverage modes but no local enforcement.
- Study notes: pair this header with `CodeGenFunction` call sites. The lifecycle is: assign counters, optionally load counts, consult `getStmtCount` during IR emission, and update `CurrentRegionCount` after each counter-affecting statement.
