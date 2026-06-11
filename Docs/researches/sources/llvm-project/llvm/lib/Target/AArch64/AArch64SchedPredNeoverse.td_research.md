# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredNeoverse.td

Source group: `group-006418-6c33edde8bc5`
Grouped report: `Docs/researches/groups/group-006418-6c33edde8bc5_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedPredNeoverse.td`
- **Purpose:** Defines Neoverse-specific scheduling predicates for common special cases in Arm server cores, and it is visibly reused by other models such as Olympus.
- **Important symbols/configuration:** Key predicates are `NeoverseNoLSL`, `NeoverseHQForm`, `NeoverseQForm`, `NeoversePdIsPg`, `NeoverseCheapIncDec`, `NeoverseMULIdiomPred`, `NeoverseZeroMove`, and `NeoverseAllActivePredicate`.
- **Dependencies/integration:** Depends on generic opcode/immediate/register helpers from `AArch64SchedPredicates.td`. Integration is through subtarget models that want predicate-controlled timing; Olympus explicitly uses `NeoverseNoLSL`, `NeoversePdIsPg`, and `NeoverseZeroMove`.
- **Notable mechanics:** Much of the file captures idioms rather than raw opcodes: `MADD/MSUB` with zero accumulator as multiply, multiple zero-move/copy forms across GPR/FP/SVE/NEON, and SVE predicate-special cases like `Pd == Pg` or `PTRUE/PTRUES ..., ALL`.
- **Risks/study notes:** These predicates are compact but semantically dense; many are alias/idiom recognizers, so correctness depends on exact operand encoding and opcode coverage. The distinction between `NeoverseCheapIncDec` and Olympus’ broader cheap-inc/dec predicate is worth noting when comparing models.
