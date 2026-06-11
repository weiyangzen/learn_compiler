# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Localizer.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Localizer.cpp`
- Purpose: moves or duplicates selected generic instructions closer to their uses to shorten live ranges, mainly for cheap/rematerializable defs such as entry-block constants.
- Important symbols: `isLocalUse`, `getNumPhiUses`, `localizeInterBlock`, `localizeIntraBlock`, `LocalizedSetVecT`, and the `PhiThreshold = 2` heuristic.
- Dependencies: `TargetTransformInfoWrapperPass`, `TargetLowering::shouldLocalize`, `GenericMachineInstrs`, `Utils`, `MachineRegisterInfo`.
- Integration role: works after IR translation / early GlobalISel formation, first cloning defs into user blocks, then sinking already-localized defs within a block.
- Risks: only the entry block is scanned for inter-block localization; code assumes one-def instructions; PHI duplication is heuristic and may increase code size; correctness depends heavily on target `shouldLocalize` only approving safe instructions to move/clone.
- Study notes: the pass memoizes one localized clone per `(MBB, original-reg)` pair, so multiple nonlocal uses in the same block reuse a single remat instead of cloning repeatedly.
