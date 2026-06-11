# Research: sources/llvm-project/llvm/lib/CodeGen/Rematerializer.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/Rematerializer.cpp`
- Purpose: implements MIR-level, target-independent rematerialization by modeling rematerializable virtual registers as a dependency DAG rooted in single-def machine instructions and cloning defs into selected regions/positions.
- Important symbols: `isIdenticalAtUse` checks VNInfo/subrange identity at use sites; `getRegDependency` filters virtual read operands; `rematerializeToRegion`/`rematerializeToPos` recursively rematerialize dependency chains; `transferUser*` rewrites users and dependency metadata; `updateLiveIntervals` rebuilds/splits LIS entries after edits.
- Analysis/build phase: `analyze()` maps instructions to user-supplied regions, scans all vregs, and `addRegIfRematerializable()` admits only single-def virtual regs whose defining MI is `TII.isReMaterializable`, fully region-contained, and only depends on safe operands.
- Integration role: sits on top of `LiveIntervals`, `MachineRegisterInfo`, `TargetInstrInfo`, and `TargetRegisterInfo`; updates actual MIR plus internal origin/remat bookkeeping, and provides `Rollbacker` support to reconstruct deleted originals and transfer users back.
- Risks: correctness depends on valid non-overlapping regions, one-def virtual registers, accurate LIS state, and the assumption that dependency graphs are acyclic; many paths mutate region starts, use maps, and intervals together, so missed `LISUpdates` or broken dependency links would desynchronize state.
- Study notes: focus on the lifecycle of a `Reg` entry (`analyze` → remat/rewrite → `updateLiveIntervals` → deletion/rollback), and on how origin/rematerialization links are maintained separately from MIR register numbers.
