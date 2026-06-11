# Research: sources/llvm-project/llvm/include/llvm/Passes/StandardInstrumentations.h

Source group: `group-006227-a33395c1e631`
Grouped report: `Docs/researches/groups/group-006227-a33395c1e631_research.md`

## `sources/llvm-project/llvm/include/llvm/Passes/StandardInstrumentations.h`

- Purpose: declares the standard in-tree pass-instrumentation suite used by the new pass manager for printing, timing, verification, CFG preservation checks, IR diffing, and crash reporting.
- Important symbols/config:
  - Instrumentation classes: `PrintIRInstrumentation`, `PrintPassInstrumentation`, `VerifyInstrumentation`, `TimeProfilingPassesHandler`, `PrintCrashIRInstrumentation`.
  - Change-reporting framework: `ChangeReporter`, `TextChangeReporter`, `IRChangedPrinter`, `IRChangedTester`, `InLineChangePrinter`, `DotCfgChangeReporter`.
  - CFG checking: `PreservedCFGCheckerInstrumentation` with `CFG` snapshots and `BBGuard` lifetime poisoning.
  - Aggregator: `StandardInstrumentations`, which owns all standard instrumentation objects and registers callbacks in one call.
- Dependencies: ties together IR, machine IR, debug metadata, pass timing, opt-bisect, sample-profile pseudo-probe verification, and command-line controlled diagnostics.
- Integration role: hooks into `PassInstrumentationCallbacks` to observe every pass transition; this is how `opt`/LLVM tooling surfaces before/after dumps, pass traces, verify-each behavior, and timing output.
- Risks:
  - Several utilities keep pre-pass snapshots/stacks; invalidation or deleted IR is explicitly handled, but the memory/runtime cost can be significant.
  - Some checkers are only meaningful under ABI-breaking checks or when module analysis managers are available.
  - Diff-based reporters only capture what their selected representation encodes; unchanged output does not guarantee identical hidden state.
- Study notes:
  - `ChangeReporter` is the main abstraction to understand first; specialized reporters differ mostly in IR serialization and comparison strategy.
  - `StandardInstrumentations` is the operational entry point; the rest are composable building blocks.
