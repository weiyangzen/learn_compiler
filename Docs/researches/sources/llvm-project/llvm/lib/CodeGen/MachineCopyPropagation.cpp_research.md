# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCopyPropagation.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCopyPropagation.cpp`
- Purpose: post-register-allocation MIR optimization pass that forwards `COPY` sources into later uses, backward-propagates some copy defs, removes redundant copies, and optionally folds spill/reload copy chains.
- Important symbols/configuration: `isCopyInstr`; `CopyTracker` state over reg units; `forwardUses`, `propagateDefs`, `forwardCopyPropagateBlock`, `backwardCopyPropagateBlock`, `eliminateSpillageCopies`; stats `NumDeletes`, `NumCopyForwards`, `NumCopyBackwardPropagated`; debug counter `machine-cp-fwd`; hidden flags `mcp-use-is-copy-instr` and `enable-spill-copy-elim`.
- Dependencies: heavily uses `TargetInstrInfo`, `TargetRegisterInfo`, `MachineRegisterInfo`, reg masks, reg units, and debug-user update hooks like `MRI->updateDbgUsersToReg`.
- Integration role: runs as both legacy and new-PM machine pass; requires `NoVRegs`, preserves CFG, and is designed for physical-register MIR after RA.
- Risks: correctness depends on subtle handling of subregisters, regmasks, early-clobbers, implicit/tied operands, reserved/constant physregs, kill/undef flags, and debug users. The spill-chain rewrite is conservative and easy to invalidate if tracker state misses an aliasing/clobber case.
- Study notes: read the pass in three layers: copy classification, `CopyTracker` invalidation rules, then the three transforms. The comments around `clobberRegUnit` and spill-chain properties explain most non-obvious invariants.
