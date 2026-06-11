# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBaseInstrInfo.h

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseInstrInfo.h`
- Purpose: central ARM `TargetInstrInfo` interface layer. It declares most ARM backend instruction semantics used after ISel: branch analysis/insertion, predication, stack-slot loads/stores, rematerialization, latency/scheduling queries, outlining, pipelining, and machine verifier hooks.
- Important symbols: `ARMBaseInstrInfo` stores `const ARMSubtarget &Subtarget`, exposes `getUnindexedOpcode()` and `expandLoadStackGuard()` as target-variant extension points, and overrides many `TargetInstrInfo` hooks. Small inline helpers like `predOps`, `condCodeOp`, `t1CondCodeOp`, `isUncondBranchOpcode`, `isCondBranchOpcode`, `isIndirectCall`, `isLegalAddressImm`, `isGather/Scatter`, and `isMVEVectorInstruction` are shared classification utilities.
- Dependencies/config: pulls in generated instruction metadata via `ARMGenInstrInfo.inc`, ARM opcode/feature constants from `ARMBaseInfo`/`ARMMCTargetDesc`, and generic CodeGen IR/MIR classes. Many APIs are tightly coupled to ARM condition codes (`ARMCC`), CPSR modeling, Thumb/Thumb2/MVE opcode sets, and machine outliner support.
- Integration role: this is the contract consumed by frame lowering, branch relaxation/placement, schedulers, GlobalISel lowering, outlining, and post-RA pseudo expansion. Free helpers at file scope are reused across other ARM backend source files.
- Risks/study notes: the header embeds a large amount of ABI- and encoding-sensitive policy as opcode lists and comments; keeping those lists synchronized with new opcodes is error-prone. Several APIs depend on exact operand positions (`getFramePred`, pred operands, address-mode immediates), so small MI format changes can silently break multiple passes.
