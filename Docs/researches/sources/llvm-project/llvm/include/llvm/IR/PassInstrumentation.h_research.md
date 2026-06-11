# Research: sources/llvm-project/llvm/include/llvm/IR/PassInstrumentation.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PassInstrumentation.h`
Purpose: callback infrastructure for observing and controlling new-pass-manager execution.

- Important symbols: `PassInstrumentationCallbacks` stores vectors of callback hooks for before/after pass, skipped pass, analysis lifecycle, analyses-cleared events, and class-name-to-pass-name mapping. `PassInstrumentation` is the lightweight handle used by pass managers.
- `runBeforePass` is the main control point: optional passes can be skipped if any registered “should run” callback returns false; required passes bypass that skip logic.
- IR units are passed to callbacks as `llvm::Any` containing `const IRUnitT*`, preserving type-erased access while discouraging mutation.
- `PassInstrumentationAnalysis` exposes `PassInstrumentation` as an analysis result so pass managers fetch it through the normal analysis manager pipeline.
- Integration role: central extension point for timing, logging, crash context, debugging, bisection-like policies, and pipeline-name remapping.
- Dependencies: new PM analysis infrastructure, `Any`, `unique_function`, `DenseMap`, and pass naming from `PassInfoMixin`.
- Risks: callback ordering matters, especially with `ToFront` insertion for after-pass hooks; invalidated-IR callbacks intentionally do not receive IR, so clients must tolerate reduced context.
- Study notes: distinguish `BeforeSkippedPass`, `BeforeNonSkippedPass`, and `ShouldRunOptionalPass`; they represent three different phases, not variants of the same event.
