# Research: sources/llvm-project/llvm/lib/Analysis/DemandedBits.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DemandedBits.cpp`
- Purpose: backward dataflow analysis computing which integer bits of each instruction/use are actually demanded.
- Key symbols:
  - `DemandedBits::performAnalysis` seeds live roots, propagates demanded masks backward, and tracks `DeadUses`.
  - `determineLiveOperandBits` contains opcode/intrinsic-specific transfer functions.
  - Helpers `determineLiveOperandBitsAdd`, `determineLiveOperandBitsSub`, and internal carry-aware logic for add/sub.
- Dependencies/integration:
  - Uses `AssumptionCache`, `DominatorTree`, `computeKnownBits`, and IR pattern matching.
  - Exposed as `DemandedBitsAnalysis` plus printer pass.
- Important behavior/configuration:
  - Roots are terminators, EH pads, and side-effecting instructions; non-integer roots mark all integer operands live.
  - Special handling exists for shifts, add/sub with known bits, bit ops, casts, select/vector element ops, and several intrinsics (`ctlz`, `cttz`, `fshl/fshr`, min/max, `bswap`, `bitreverse`).
  - Unsupported opcodes default to conservative behavior.
- Risks/study notes:
  - Analysis is scalar-bitwidth based even for int vectors; it tracks per-lane shape only coarsely.
  - If an output is known entirely dead, operand uses may be marked dead even without explicit `DeadUses` entries.
  - Precision depends on `computeKnownBits`; when that is weak, demanded masks stay broad.
