# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiISelLowering.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiISelLowering.h`
Purpose: interface for Lanai DAG lowering hooks. Important symbols: public custom lowerers for compare/select/addressing/shifts/varargs, overrides for call/return/formal-args, inline-asm matching, DAG combine, and `computeKnownBitsForTargetNode`; private helpers split C calling convention lowering into call-site, callee-arg, and result handling. Dependencies/integration: imported by subtarget and target machine as the target lowering implementation. Risks/study notes: header shows the class surface clearly; actual ABI and legality decisions live entirely in the `.cpp`.
