# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRExpandPseudoInsts.cpp

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRExpandPseudoInsts.cpp`
Purpose: post-register-allocation machine pass that expands AVR pseudo instructions into concrete machine instructions before post-regalloc scheduling.

Important symbols/configuration: `AVRExpandPseudo` iterates each block repeatedly until no pseudos remain, capped by `ExpandCount < 10`. It contains many targeted expanders for 16-bit arithmetic/logical ops, program-memory loads, atomic ops, stack-pointer pseudos, multi-byte loads/stores, shifts/rotates, sign/zero extension, and special SP read/write sequences. Helper methods preserve memrefs and manually manage implicit `SREG` dead/kill flags.

Dependencies/integration: relies heavily on `AVRInstrInfo`, `AVRRegisterInfo::splitReg`, `AVRSubtarget` feature predicates, and opcode definitions from `AVRMCTargetDesc.h`. Many selector/lowering stages intentionally emit pseudos expecting this pass to legalize them.

Risks/study notes: several pseudo cases are explicitly unimplemented and `llvm_unreachable` (`LPMWRdZPi`, `ELPMBRdZPi`, `ELPMWRdZPi`, `RORW`, `ROLW`, some shift-immediate cases outside enumerated values). Expansion correctness is very stateful: pointer restoration, low-byte-first ordering, and SREG carry propagation are encoded manually. `expandASRW14Rd` erases the original MI but returns `false`, which looks inconsistent with the pass’s “modified” contract and deserves scrutiny. The pass also uses repeated expansion rounds, which hints some generated instructions are themselves pseudos.
