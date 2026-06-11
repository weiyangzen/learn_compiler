# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LostDebugLocObserver.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LostDebugLocObserver.cpp`
- Purpose: tracks whether debug locations from changed/erased instructions reappear on replacement instructions between checkpoints.
- Important symbols: `analyzeDebugLocations`, `checkpoint`, `createdInstr`, `erasingInstr`, `changingInstr`, `changedInstr`, and `irTranslatorNeverAddsLocations`.
- Dependencies: `MachineInstr`, `DebugLoc`, debug logging via `DEBUG_WITH_TYPE`, small pointer sets; the lost-location counter is maintained externally via the class definition/header.
- Integration role: acts as a GISel change observer for transforms that want cheap debug-info regression detection without a full verifier pass.
- Risks: line-0 locations are treated as covering all remaining lost locations; only instructions registered through observer callbacks are considered potential carriers; the “IRTranslator never adds locations” whitelist is policy embedded in code.
- Study notes: `changingInstr`/`changedInstr` is the key pair for in-place mutation, while `erasingInstr` records locations that must later be “rediscovered” on created or rewritten instructions.
