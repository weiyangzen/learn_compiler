# Research: sources/llvm-project/llvm/lib/CodeGen/StackSlotColoring.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackSlotColoring.cpp`
Purpose: reuses non-overlapping spill stack slots to reduce frame size, then rewrites frame references and performs small dead-store cleanup.

Important symbols/configuration:
- Hidden options: `-no-stack-slot-sharing`, `-ssc-dce-limit`.
- Core state: `SSIntervals`, `SSRefs`, `OrigAlignments`, `OrigSizes`, per-stack-ID `AllColors`/`UsedColors`/`NextColors`.
- `ColorAssignmentInfo` uses either a single `LiveInterval` or a lazily-constructed `LiveIntervalUnion` to test interference efficiently.
- Main flow: `ScanForSpillSlotRefs()`, `InitializeSlots()`, `ColorSlot()`, `ColorSlots()`, `RewriteInstruction()`, `RemoveDeadStores()`.

Dependencies:
- `LiveStacks`, `LiveIntervals`, `SlotIndexes`, `MachineBlockFrequencyInfo`, `MachineFrameInfo`, `PseudoSourceValueManager`.
- Preserves several RA-era analyses because some targets invoke this during split RA pipelines.

Integration role:
- Post-spill optimization over frame indices; updates both FI operands and `MachineMemOperand` pseudo-values.
- Removes unused stack objects from `MachineFrameInfo`.

Risks:
- Assumes ordering heuristic “smaller FI is better color” within each stack ID.
- Sharing is forbidden across different stack IDs; violation is asserted against.
- Dead-store elimination is intentionally local and simplistic; only adjacent load/store or trivial same-slot copies are removed.
- Manual `LiveIntervalUnion` placement/destruction via byte buffer is low-level and easy to misuse if refactored.

Study notes:
- The per-stack-ID coloring is important because LLVM frame objects can live in multiple logical stack regions.
- `SSRefs` exists because `MachineMemOperand` instances may be shared across instructions, so in-place retargeting must avoid cascading alias mistakes.
