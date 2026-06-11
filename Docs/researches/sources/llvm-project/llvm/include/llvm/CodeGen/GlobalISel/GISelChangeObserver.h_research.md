# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelChangeObserver.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/GISelChangeObserver.h`
- Purpose: defines the notification interface for MIR mutations performed by GlobalISel passes.
- Important symbols/configuration: abstract `GISelChangeObserver` with `erasingInstr`, `createdInstr`, `changingInstr`, `changedInstr`, plus ABI-exposed bulk hooks `changingAllUsesOfReg` and `finishedChangingAllUsesOfReg`; `GISelObserverWrapper` fans events out to multiple observers.
- Dependencies: uses `MachineFunction::Delegate` to observe insertion/removal, `SmallPtrSet` to track “changing all uses” state, and several RAII installers for scoped registration.
- Integration role: provides the common observation contract shared by legalizer, combiner, selector, worklists, and any caching analysis that must stay synchronized with MIR edits.
- Risks: comments explicitly warn that duplicate notifications may happen; observers must be idempotent or deduplicate. The wrapper forwards `created/erasing` through `MachineFunction::Delegate`, but not every mutation path automatically implies `changing/changed`.
- Study notes: the RAII installer classes are the operational entry point for attaching observers safely around a pass or subphase; the distinction between delegate callbacks and explicit mutation callbacks matters.
