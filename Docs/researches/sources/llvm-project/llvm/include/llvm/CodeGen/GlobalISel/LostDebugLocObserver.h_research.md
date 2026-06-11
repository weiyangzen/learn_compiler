# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LostDebugLocObserver.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LostDebugLocObserver.h`
- Purpose: declares an observer that tracks whether MIR rewrites lose `DebugLoc` information between logical checkpoints.
- Important symbols: `LostDebugLocObserver` derives from `GISelChangeObserver`; fields are `DebugType`, `LostDebugLocs`, `PotentialMIsForDebugLocs`, and `NumLostDebugLocs`. Public API is `checkpoint`, `getNumLostDebugLocs`, and the four change callbacks `createdInstr`, `erasingInstr`, `changingInstr`, `changedInstr`.
- Dependencies: `GISelChangeObserver`, `DebugLoc`, `MachineInstr`, `SmallSet`, and `SmallPtrSet`.
- Integration role: intended to wrap transformation phases such as legalization steps. Callers mark checkpoints after a coherent rewrite, letting the observer detect whether debug locations disappeared during the change sequence.
- Risks: the observer is diagnostic, not restorative. Its usefulness depends on callers placing checkpoints around manageable transformation regions; the comment explicitly allows skipping checks for harder phases.
- Study notes: this is infrastructure for debug-info hygiene. Read it alongside any pass or helper that accepts a `LostDebugLocObserver &`, especially `LegalizerHelper`, because that shows where LLVM expects debug-location loss to be audited.
