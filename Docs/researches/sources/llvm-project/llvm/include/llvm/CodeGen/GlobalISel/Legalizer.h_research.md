# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Legalizer.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Legalizer.h`
- Purpose: declares the GlobalISel `Legalizer` pass and its top-level machine-function legalization entrypoint.
- Important symbols/configuration: `Legalizer` is a `MachineFunctionPass`; `MFResult` reports `{Changed, FailedOn}`; pass properties require SSA and set `Legalized` while clearing `NoPHIs`/`NoVRegs`; static `legalizeMachineFunction(...)` takes legality info, observers, lost-debug-location observer, MIR builder, libcall lowering, and value tracking.
- Dependencies: depends on `GISelValueTracking`, `MachineFunctionPass`, `MachineIRBuilder`, `LegalizerInfo`, `GISelChangeObserver`, and libcall/debug helpers.
- Integration role: pipeline stage between IR translation and instruction selection that rewrites target-illegal generic MIR into forms expected to be selectable.
- Risks: legalization failure is surfaced as `FailedOn` instruction; because the pass clears strong machine-function properties on exit, downstream stages depend on full completion, not partial progress.
- Study notes: this header is intentionally thin; the important architectural point is that legalization is exposed both as a pass and as a reusable static routine for other callers.
