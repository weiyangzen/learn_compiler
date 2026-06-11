# Research: sources/llvm-project/llvm/include/llvm/CodeGen/FastISel.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/FastISel.h`
- Purpose: declares LLVM’s fast-path instruction selector for quickly lowering simple IR to MIR with limited legality/optimization support.
- Important symbols: `FastISel` owns function/machine context (`FunctionLoweringInfo`, `MachineFunction`, `MRI`, `MFI`, `MCP`, target lowering interfaces, local value maps); `CallLoweringInfo` captures call lowering state including tail-call flags, result regs, argument metadata; many `fastEmit*`, `select*`, and materialization helpers define the main extension surface.
- Dependencies/integration: sits between IR and MIR; depends on `TargetLowering`, `MachineInstrBuilder`, calling-conv metadata, debug lowering, `FunctionLoweringInfo`, libcall lowering, and target-specific overrides (`fastSelectInstruction`, `fastLowerCall`, `tryToFoldLoadIntoMI`, constant materializers).
- Risks/study notes: this API is broad and stateful, with insertion-point management (`EmitStartPt`, `LastLocalValue`, `SavedInsertPt`) and local CSE-like caching; unsupported IR falls back elsewhere; correctness around PHIs, debug lowering, and cross-block value maps is subtle and study-worthy.
