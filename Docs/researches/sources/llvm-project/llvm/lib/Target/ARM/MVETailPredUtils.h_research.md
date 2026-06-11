# Research: sources/llvm-project/llvm/lib/Target/ARM/MVETailPredUtils.h

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVETailPredUtils.h`
Purpose: shared inline utilities for ARM low-overhead and tail-predicated loop pseudos, used by multiple ARM backend passes.

Important symbols/configuration:
- Opcode classification/mapping helpers: `VCTPOpcodeToLSTP`, `getTailPredVectorWidth`, `isVCTP`, `isDoLoopStart`, `isWhileLoopStart`, `isLoopStart`.
- Structural helper `getWhileLoopStartTargetBB`.
- Reversion helpers: `RevertWhileLoopStartLR`, `RevertDoLoopStart`, `RevertLoopDec`, `RevertLoopEnd`.

Dependencies:
- Depends on ARM opcode enums and generic machine-instr builders/operands.
- Assumes callers provide `TargetInstrInfo` and correct pseudo opcode kinds.

Integration role:
- Encapsulates pseudo-to-explicit-instruction fallback logic.
- Lets optimization/legalization passes switch between compact low-overhead loop forms and ordinary Thumb2 cmp/sub/branch sequences without duplicating builder code.

Risks:
- Mostly assertion-guarded; passing the wrong pseudo kind is programmer error.
- Reversion routines encode exact operand positions, so operand layout changes in TableGen/pseudos would require synchronized updates here.

Study notes:
- This header is the contract layer for “undoing” low-overhead loop pseudos.
- The helpers clarify the semantic model: while-loop starts hold exit targets, loop-end pseudos imply decrement/compare/branch behavior.
