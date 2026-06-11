# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelDAGToDAG.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelDAGToDAG.cpp`
- Purpose: final SelectionDAG-to-machine-instruction selector, layering CSKY-specific custom selection on top of the generated matcher in `CSKYGenDAGISel.inc`.
- Important symbols: `Select` special-cases `UADDO_CARRY`, `USUBO_CARRY`, `GLOBAL_OFFSET_TABLE`, `FrameIndex`, `CSKYISD::BITCAST_TO_LOHI`, and inline asm; helpers `selectAddCarry`, `selectSubCarry`, `selectBITCAST_TO_LOHI`, and `selectInlineAsm` map carry semantics and 64-bit pair handling onto CSKY machine ops.
- Integration, risks, study notes: depends on subtarget feature bits, register classes like `GPRPairRegClass`, and custom nodes produced by lowering; the densest logic is inline asm rewriting, which rewires glue and register operands to force paired GPR allocation for some 64-bit `%r` uses.
