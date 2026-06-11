# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineIRBuilder.cpp

Source group: `group-006281-4d1f3749a75b`
Grouped report: `Docs/researches/groups/group-006281-4d1f3749a75b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/MachineIRBuilder.cpp`
- Purpose: implements the central builder API for constructing generic Machine IR, plus debug/value/memory/vector/atomic/intrinsic helpers and debug-assert validation.
- Important symbols: `setMF`, `buildInstrNoInsert`, `insertInstr`, `build*DbgValue`, `buildFrameIndex`, `buildGlobalValue`, `buildConstant`/`buildFConstant`, `buildLoad`/`buildStore`, vector merge/unmerge/build/shuffle helpers, atomic builders, and the final `buildInstr(...)` validator switch.
- Dependencies: `MachineFunction`, `MachineInstrBuilder`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetLowering`, `TargetOpcodes`, LLVM IR constants/metadata.
- Integration role: this is the common construction layer used by GlobalISel legalization, combines, selection, and optimization passes; it centralizes MMO creation and operand/type checks.
- Risks: most structural validation is `assert`-only; some helpers intentionally clear debug locations on synthesized constants/step/vscale instructions; pointer-materialization helpers can alias the result to the base register on zero offsets; several comments note incomplete legality/address-cast handling.
- Study notes: the big `buildInstr` switch is the contract surface for operand shape/type invariants; when researching a builder bug, inspect both the specific helper and the generic validator path it funnels into.
