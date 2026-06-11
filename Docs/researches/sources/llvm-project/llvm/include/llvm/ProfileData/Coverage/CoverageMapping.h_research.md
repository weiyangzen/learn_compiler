# Research: sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMapping.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMapping.h`

- Purpose: defines LLVM’s source-coverage data model, on-disk record layouts, evaluation logic for counters/MC/DC, and the high-level `CoverageMapping` query API consumed by tools like `llvm-cov`.
- Important symbols/config:
  - Error model: `coveragemap_error`, `CoverageMapError`.
  - Counter system: `Counter`, `CounterExpression`, `CounterExpressionBuilder`, `CounterMappingContext`.
  - Region model: `CounterMappingRegion` with region kinds for code, expansions, skipped code, gaps, branches, MC/DC decision/branch regions.
  - Evaluated data: `CountedRegion`, `FunctionRecord`, `ExpansionRecord`, `CoverageSegment`, `CoverageData`.
  - MC/DC: `MCDCRecord`, nested `TestVector`, and `mcdc::TVIdxBuilder`.
  - Query façade: `CoverageMapping`, `FunctionRecordIterator`, `InstantiationGroup`, `LineCoverageStats`, `LineCoverageIterator`.
  - Binary layout/ABI structs: `CovMapFunctionRecordV1/V2/V3`, `CovMapHeader`, `CovMapVersion`, testing-format magic/version, `CovMapTraits`.
- Dependencies: deep coupling with instrumentation profiles (`InstrProf.h`), object/build IDs, VFS, endian helpers, and MC/DC parameter types.
- Integration role: this header is the semantic bridge from encoded frontend-emitted coverage maps plus runtime profile counts to file/function/line/branch coverage views.
- Risks:
  - Multiple format versions and packed structs mean layout/endian/alignment mistakes are high-impact.
  - Coverage filename lookup is intentionally hash-imprecise (`FilenameHash2RecordIndices`); callers must tolerate collisions.
  - Branch and MC/DC semantics are more complex than simple line counts; tools that ignore `BranchRegion`/decision records will under-report fidelity.
- Study notes:
  - The abstraction layers are: encoded records -> `CounterMappingRegion`/expressions -> `CounterMappingContext::evaluate` -> `FunctionRecord`/`CoverageData`.
  - `CovMapVersion` comments are a concise change log for format evolution and are worth reading first.
