# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiISelLowering.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiISelLowering.cpp`
Purpose: main SelectionDAG lowering for Lanai, defining legal/custom/expanded ops, call/return lowering, inline-asm constraints, custom DAG combines, and known-bits behavior. Important symbols: `LanaiLowerConstantMulThreshold`, `LowerOperation`, `CC_Lanai32_VarArg`, `LowerCCCArguments/LowerCCCCallTo/LowerCallResult`, `IntCondCCodeToICC`, custom lowerers for addresses/jumptables/shifts/varargs/frame/return address, and select-folding helpers used by `PerformDAGCombine`. Dependencies/integration: ties `LanaiSubtarget`, `LanaiMachineFunctionInfo`, `LanaiTargetObjectFile`, generated calling-conv logic, `LanaiISD` nodes from TableGen, and `LanaiRegisterInfo`/preserved masks into the DAG pipeline. Risks/study notes: many choices are ABI- and ISA-specific but only partially generalized; tail calls are disabled, atomics unsupported, jump tables heavily discouraged, dynamic alloca relies on later pseudo expansion, and constant-mul lowering uses heuristic instruction counting that may drift from real cost.
