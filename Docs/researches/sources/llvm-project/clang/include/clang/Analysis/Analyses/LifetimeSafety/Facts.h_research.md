# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Facts.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/Facts.h`
- Purpose: defines the event vocabulary (“facts”) used by the lifetime-safety analysis and the manager storing them per CFG block.
- Important symbols:
  - Base class `Fact` with `Kind` enum: `Issue`, `Expire`, `OriginFlow`, `Use`, `MovedOrigin`, `TestPoint`, `OriginEscapes`, `InvalidateOrigin`, `KillOrigin`.
  - Concrete fact types: `IssueFact`, `ExpireFact`, `OriginFlowFact`, `ReturnEscapeFact`, `FieldEscapeFact`, `GlobalEscapeFact`, `UseFact`, `InvalidateOriginFact`, `MovedOriginFact`, `TestPointFact`, `KillOriginFact`.
  - `ProgramPoint = const Fact *` with “after” semantics.
  - `FactManager`: owns facts in a bump allocator, assigns `FactID`, stores per-block fact lists, exposes managers for loans/origins.
- Dependencies: AST decl/expression nodes, `Loans`, `Origins`, `Utils`, CFG, `AnalysisDeclContext`, LLVM containers/debug.
- Integration role: facts are the IR bridging AST/CFG event extraction (`FactsGenerator`) and later dataflow analyses (`LoanPropagation`, `LiveOrigins`, `MovedLoans`, checker).
- Risks / subtle points:
  - `ProgramPoint` identity is pointer-based to allocated `Fact` objects; fact lifetime must outlive all analyses.
  - Ordering within a block matters because program points are “after fact”; `FactManager::addBlockFacts` preserves provided sequence.
  - `UseFact` distinguishes read vs write with `markAsWritten`; misuse would directly affect false positives for use-after-free.
- Study notes: the most important conceptual split is between storage events (`Issue`, `Expire`, `Invalidate`, `Kill`) and propagation/use events (`OriginFlow`, `Use`, `MovedOrigin`, escapes).
