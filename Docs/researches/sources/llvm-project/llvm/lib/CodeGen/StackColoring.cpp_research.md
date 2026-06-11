# Research: sources/llvm-project/llvm/lib/CodeGen/StackColoring.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StackColoring.cpp`
Purpose: merges non-overlapping stack slots using machine-level lifetime markers or first-use analysis to reduce frame size.

Important symbols/config:
- User flags: `DisableColoring`, `ProtectFromEscapedAllocas`, `LifetimeStartOnFirstUse`.
- `StackColoring::BlockLifetimeInfo`: per-block bitvectors for `Begin`, `End`, `LiveIn`, `LiveOut`.
- `collectMarkers`: scans `LIFETIME_START/END`, tracks interesting/conservative slots, handles first-use fallback, catch objects, `setjmp`, and multiple-marker conservatism.
- `calculateLocalLiveness`: forward dataflow over bitvectors.
- `calculateLiveIntervals`: converts block liveness plus start/end points into `LiveInterval`s and `LiveStarts`.
- `run`: drives marker collection, optional early exit, interval construction, optional invalidation of escaped allocas, greedy size-sorted merging, instruction/MMO/debug-info remapping, then marker removal.
- `remapInstructions`: updates frame indices, debug info, MMOs, underlying allocas, SSP layout, and Windows EH catch object frame indices.

Dependencies/integration:
- Machine pass requiring `SlotIndexes`; interacts with `MachineFrameInfo`, machine operands/MMOs, `PseudoSourceValueManager`, debug info, and WinEH metadata.
- Uses `LiveInterval` here as a convenient interval container, not as the main regalloc analysis.

Risks:
- First-use lifetime inference is more aggressive and can be unsound if uses escape marker regions; conservative-slot detection and `ProtectFromEscapedAllocas` are the safety valves.
- Greedy merge is pairwise and size-ordered, not globally optimal.
- IR-level alloca RAUW plus MMO alias-info stripping is invasive; preserving aliasing/debug correctness is a major concern.
- Empty or invalidated intervals are skipped, which may leave optimization opportunities on the table.

Study notes:
- The long file comment is essential; it explains why “first use” can improve coloring yet needs conservative fallback.
- Interference test is asymmetric on start points: merge allowed only if each interval is not live at the other’s possible start sites.
- The pass both optimizes and canonicalizes by always removing lifetime markers at the end.
