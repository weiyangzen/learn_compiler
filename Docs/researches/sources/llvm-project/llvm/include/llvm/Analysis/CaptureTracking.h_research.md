# Research: sources/llvm-project/llvm/include/llvm/Analysis/CaptureTracking.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CaptureTracking.h`
- Purpose: APIs for pointer-capture analysis over def-use chains, including whole-function, path-sensitive-before-instruction, and callback-driven traversals.
- Important symbols/config: `PointerMayBeCaptured` overloads, `CaptureResult`, `FindEarliestCapture`, `UseCaptureInfo`, abstract `CaptureTracker`, `DetermineUseCaptureKind`, and tunable exploration limit via `getDefaultMaxUsesToExploreForCaptureTracking()` / `MaxUsesToExplore`.
- Dependencies/integration: works with `Value`, `Use`, `Instruction`, `Function`, `DominatorTree`, `LoopInfo`, `CaptureComponents`/`ModRef`. It is foundational for aliasing, escape analysis, stack promotion, and transform legality checks.
- Risks: analysis intentionally gives up after too many uses and becomes conservative; comments explicitly exclude captures through based-on values or implicit global/external effects, so callers must understand the scope.
- Study notes: distinguish “direct use capture” vs “capture through returned derived value” via `UseCaptureInfo::{UseCC,ResultCC}`; the tracker API is the extensibility point.
