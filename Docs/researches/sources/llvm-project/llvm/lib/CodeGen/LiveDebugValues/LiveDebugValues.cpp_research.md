# Research: sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/LiveDebugValues.cpp

Source group: `group-006284-1abc35bfb956`
Grouped report: `Docs/researches/groups/group-006284-1abc35bfb956_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveDebugValues/LiveDebugValues.cpp`

- Purpose: pass registration and implementation selection. This file does not perform dataflow itself; it chooses between the legacy VarLoc engine and the newer instr-ref engine.
- Important symbols/configuration:
  - `ForceInstrRefLDV`: forces instr-ref implementation even for normal `DBG_VALUE` input.
  - `experimental-debug-variable-locations`: user-facing switch controlling default use of instruction-reference variable tracking.
  - `InputBBLimit` and `InputDbgValueLimit`: compile-time guardrails forwarded to the implementation; if both are exceeded, range extension may be disabled.
  - `LiveDebugValuesLegacy` and `LiveDebugValuesPass`: legacy and new-pass-manager wrappers.
  - `debuginfoShouldUseDebugInstrRef`: current default policy enables instr-ref by default on `x86_64` unless explicitly disabled.
- Dependencies:
  - Depends on `LiveDebugValues.h`, pass plumbing (`MachineFunctionPass`, `PassRegistry`, `InitializePasses`), `MachineDominatorTree`, `TargetPassConfig`, and `TargetMachine`.
- Integration role:
  - `LiveDebugValues::run` checks `MF.useDebugInstrRef()` and overrides, builds a dominator tree only for instr-ref mode, then delegates via `LDVImpl::ExtendRanges`.
  - This is the only visible policy layer deciding which backend implementation runs for a machine function.
- Risks/edge cases:
  - Behavior changes by target and command-line flags; debugging pass differences requires checking both `MF.useDebugInstrRef()` and `ForceInstrRefLDV`.
  - Input limits are coarse-grained; they trade completeness for compile-time safety in large functions.
- Study notes:
  - If behavior differs between pipelines, start here to confirm which implementation is active.
  - The pass preserves CFG analyses when it changes only debug instructions.
