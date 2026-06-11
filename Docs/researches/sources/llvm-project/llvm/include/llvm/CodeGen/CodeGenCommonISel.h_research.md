# Research: sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenCommonISel.h

Source group: `group-006169-446f08bd21a9`
Grouped report: `Docs/researches/groups/group-006169-446f08bd21a9_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/CodeGenCommonISel.h`
- Purpose: declares utilities shared by SelectionDAG and GlobalISel, mainly stack protector emission support plus a few generic lowering helpers.
- Important symbols: `StackProtectorDescriptor`, `initialize/reset` methods, `findSplitPointForStackProtector`, `invertFPClassTestIfSimpler`, `salvageDebugInfoForDbgValue`.
- Dependencies: `MachineBasicBlock`, `TargetInstrInfo`, MIR debug info, and FP class enums.
- Integration role: common abstraction for emitting stack-protector checks late enough to preserve tail-call decisions while remaining largely target-independent.
- Risks: the stack-protector flow is stateful across BBs/functions (`ParentMBB`, `SuccessMBB`, `FailureMBB`); incorrect reset discipline would miswire CFG edges. The split-point helper exists specifically because physical-register terminator sequences cannot be naively moved across blocks.
- Study notes: the long comment is important; it explains why stack-protector generation moved from IR structure changes to ISel/MIR-level block manipulation.
