# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEInfo.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CSEInfo.cpp`
- Purpose: implements GlobalISel local machine-instruction CSE analysis, including instruction profiling, opcode policy, and change-observer integration.
- Important symbols/config: `UniqueMachineInstr` wraps `MachineInstr` for `FoldingSet`; `CSEConfigFull` vs `CSEConfigConstantOnly` decide which opcodes are CSE candidates; `GISelCSEInfo` owns `CSEMap`, `InstrMapping`, temporary-record handling, and verification.
- Dependencies: `MachineRegisterInfo` typing (`LLT`, RC/RB attrs) is part of profiling via `GISelInstProfileBuilder`; new and legacy analyses are both provided; observer hooks react to instruction creation/change/erase.
- Integration role: shared analysis backing GlobalISel builders/combines; default config varies with `CodeGenOptLevel`.
- Risks: CSE scope is local to an MBB in `getNodeIfExists()` despite global storage; operand profiling only handles a subset of operand kinds and asserts on unexpected implicit operands; invalidation correctness depends on all mutators notifying the observer.
- Study notes: profile structure is “MBB + opcode + dst typing + source operands + flags”; understanding `handleRecordedInsts()` is key because newly built instructions are staged before being canonicalized in the map.
