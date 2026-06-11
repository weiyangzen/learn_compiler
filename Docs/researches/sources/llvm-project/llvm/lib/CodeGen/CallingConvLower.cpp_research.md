# Research: sources/llvm-project/llvm/lib/CodeGen/CallingConvLower.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CallingConvLower.cpp`
- Purpose: implements `CCState`, the shared utility for assigning calling-convention locations for formal args, call operands/results, returns, byval handling, and musttail forwarding analysis.
- Important symbols/configuration: constructor initializes `UsedRegs`, `StackSize`, and alignment state; key APIs include `HandleByVal`, `MarkAllocated`, `AnalyzeFormalArguments`, `AnalyzeReturn`, `AnalyzeCallOperands`, `AnalyzeCallResult`, `getRemainingRegParmsForType`, `analyzeMustTailForwardedRegisters`, and `resultsCompatible`.
- Dependencies/integration: heavily uses target hooks via `TargetLowering`, `TargetRegisterInfo`, and client-provided `CCAssignFn`; it updates `MachineFrameInfo` max alignment and accumulates `CCValAssign` records used by lowering.
- Risks/study notes: register-allocation tracking is alias-aware; `getRemainingRegParmsForType` intentionally leaves probed regs marked allocated while rewinding stack/location state; compatibility checks compare actual assigned locations, not just CC IDs.
