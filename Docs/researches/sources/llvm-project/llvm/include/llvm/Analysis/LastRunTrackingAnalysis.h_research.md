# Research: sources/llvm-project/llvm/include/llvm/Analysis/LastRunTrackingAnalysis.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LastRunTrackingAnalysis.h`
- Purpose: analysis for skipping idempotent passes when the IR has not changed since their last compatible run.
- Important symbols: `LastRunTrackingInfo` with `PassID`, `OptionPtr`, `CompatibilityCheckFn`; APIs `shouldSkip` and `update`; `LastRunTrackingAnalysis` as both function and module analysis.
- Dependencies: `DenseMap`, new-PM analysis mixins, `std::function`.
- Integration role: memoizes “last pass run state” at module/function scope so passes satisfying `P(P(x)) == P(x)` can be elided.
- Risks: compatibility is user-defined and type-erased; mismatched option types across runs would be unsafe if callers violate the contract. Conservative invalidation by pass manager is essential to soundness.
- Study notes: on change, tracked set resets to just the mutating pass; on no-change, the pass is added to the skip set.
