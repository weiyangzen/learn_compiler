# Research: sources/llvm-project/llvm/lib/Target/ARM/MVETPAndVPTOptimisationsPass.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVETPAndVPTOptimisationsPass.cpp`
Purpose: pre-regalloc `MachineFunctionPass` for ARM MVE that rewrites low-overhead loop pseudos and MVE predicate flows so later passes, especially low-overhead loop lowering and VPT block insertion, see simpler and more legal machine IR.

Important symbols/configuration:
- Hidden flags `arm-enable-merge-loopenddec` and `arm-set-lr-predicate` gate major transforms.
- `MVETPAndVPTOptimisations::runOnMachineFunction` requires/preserves `MachineLoopInfo` and `MachineDominatorTree`.
- `findLoopComponents` reconstructs the loop pseudo chain: start, PHI, dec, end.
- Loop transforms: `LowerWhileLoopStart`, `MergeLoopEnd`, `ConvertTailPredLoop`.
- Predicate/VCCR transforms: `ReplaceVCMPsByVPNOTs`, `ReplaceConstByVPNOTs`, `ReduceOldVCCRValueUses`, `ConvertVPSEL`, `HintDoLoopStartReg`.

Dependencies:
- ARM target helpers from `MVETailPredUtils.h`, `Thumb2InstrInfo.h`, `ARMSubtarget.h`, and machine analyses like `MachineRegisterInfo`, dominators, loops.
- Uses MVE-specific predicate helpers such as `findFirstVPTPredOperandIdx`, `getVPTInstrPredicate`, `isVCTP`, and ARM opcodes/predication enums.

Integration role:
- Bridges generic loop pseudos and final ARM/MVE encodings.
- Normalizes while-loop setup into `t2WhileLoopStartLR`, merges `t2LoopDec` + `t2LoopEnd` into `t2LoopEndDec`, upgrades low-overhead loops to tail-predicated variants, and reduces VCCR lifetime pressure before register allocation.
- Prepares `MVEVPTBlockPass` by making larger, cleaner VPT-compatible predicate regions.

Risks:
- Many transforms assume strict loop shapes, exact PHI arity/order, and COPY-only def-use chains; unusual MIR can cause early bailouts.
- Reversion paths are safety-critical: illegal LR users, calls, or extra copies revert low-overhead constructs back to explicit cmp/branch/sub sequences.
- VCCR/VPNOT rewrites depend on kill-flag maintenance and dominance; mistakes here can silently corrupt predicate semantics.
- `ConvertVPSEL` is explicitly a semantic approximation for tail-predicated cases.

Study notes:
- Read in two passes: low-overhead loop legalization first, then VCCR/VPT optimization patterns.
- The central invariant is “preserve semantics while reducing pressure on LR/VPR/VCCR and making later backend passes pattern-matchable.”
