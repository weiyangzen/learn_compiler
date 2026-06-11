# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DbgEntityHistoryCalculator.cpp

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DbgEntityHistoryCalculator.cpp`
- Purpose: computes per-variable and per-label history over machine instructions, turning DBG_VALUE / DBG_LABEL streams plus clobbers into location-range histories.
- Important symbols:
  - `InstructionOrdering::initialize/isBefore`: gives meta instructions the previous real-instruction ordinal to reason about visible code positions.
  - `DbgValueHistoryMap::startDbgValue`, `startClobber`, `Entry::endEntry`: append/update range events.
  - `trimLocationRanges`: drops variable locations that never intersect the variable’s lexical scope.
  - Helpers `handleNewDebugValue`, `clobberRegEntries`, `clobberRegisterUses`: maintain live variable-to-register tracking.
  - `calculateDbgEntityHistory`: main traversal over all machine instructions.
- Dependencies:
  - Uses `LexicalScopes`, `MachineInstr`, `TargetRegisterInfo`, `TargetLowering`, `DIExpression`, and register alias iteration.
- Integration role:
  - Produces the `DbgValues`/`DbgLabels` maps consumed later by `DebugHandlerBase` and ultimately by DWARF/CodeView emitters.
  - Encodes backend-facing liveness semantics: ranges are terminated on defs, regmasks, basic-block ends, and overlapping DBG_VALUEs.
- Risks / edge cases:
  - Ranges never cross basic-block boundaries by design; this simplifies logic but can lose fidelity.
  - Register-mask clobbering and alias traversal can be expensive and subtle.
  - Several assumptions are asserted: valid debug intrinsics, consistent inlined-at info, tracked register presence.
  - `trimLocationRanges` only removes wholly out-of-scope ranges; it does not partially trim leaking ranges.
- Study notes:
  - The two core maps are `RegVars` and `LiveEntries`; understanding those explains most of the algorithm.
  - This file is format-agnostic and sits below both DWARF and CodeView emission.
