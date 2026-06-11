# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitSimplify.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBitSimplify.cpp`
- Purpose: late Hexagon `MachineFunctionPass` pipeline for bit-level cleanup and canonicalization. It uses `BitTracker` facts plus dominator-tree traversal to replace derived values with simpler copies/constants/extracts/combine/store forms, then re-runs local DCE.
- Important symbols/config:
  - CLI toggles: `hexbit-keep-tied`, `hexbit-extract`, `hexbit-bitsplit`, `hexbit-max-extract`, `hexbit-max-bitsplit`, `hexbit-registerset-limit`.
  - `RegisterSet`: virtual-register set with `BitVector` storage and LRU eviction bounded by `RegisterSetLimit`; used to track “available” dominating defs.
  - `Transformation`: common interface for dominator-order block walks; concrete passes are `ConstGeneration`, `RedundantInstrElimination`, `CopyGeneration`, `CopyPropagation`, `BitSimplification`.
  - `DeadCodeElimination` is custom because target-independent DCE would touch lifetime markers, which this code avoids.
- Dependencies:
  - Heavy use of `BitTracker`, `HexagonEvaluator`, `MachineRegisterInfo`, `MachineDominatorTree`, `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`.
  - Opcode-specific reasoning is embedded directly in helpers like `getUsedBitsInStore`, `getUsedBits`, `isLossyShiftLeft/Right`, and simplifiers for compares/stores/extracts.
- Integration role:
  - `runOnMachineFunction` sequences: DCE -> bit-tracking analysis -> constant generation -> redundant-instr elimination -> copy generation/propagation -> DCE -> bit simplification -> final cleanup.
  - `HexagonLoopRescheduling` is a second `MachineFunctionPass` in the same file; it uses bit-tracker facts to move loop-end “bit shuffle” chains to loop headers/preheaders when they match loop-carried/preheader patterns.
- Risks:
  - Many transforms are opcode whitelist based; missing or newly added opcodes silently reduce optimization quality.
  - `RegisterSet` LRU eviction can drop availability facts on large functions, affecting profitability and possibly reproducibility of transforms.
  - Tied/subregister handling is delicate; helpers intentionally refuse some replacements when tied operands are present.
  - `CopyGeneration::processBlock` sets `Changed` but never flips it when it actually inserts copies; visible behavior may still change because later passes observe replacements, but the local changed flag looks suspect.
  - Several transforms insert new instructions and update `BitTracker` incrementally; stale tracker state is explicitly called out as a hazard in redundant-instr elimination.
- Study notes:
  - The most important reasoning entry points are `getSubregMask`, `getFinalVRegClass`, `isTransparentCopy`, and `computeUsedBits`.
  - For loop work, read `PhiInfo`, `isShuffleOf`, `isSameShuffle`, and `moveGroup`; the pass is narrowly targeted at loop-carried bit-shuffle/store preparation.
