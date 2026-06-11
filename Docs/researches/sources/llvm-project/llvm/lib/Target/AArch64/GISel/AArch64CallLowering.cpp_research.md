# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.cpp

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.cpp`
- This is the GlobalISel call-lowering implementation for AArch64: it lowers formal args, outgoing calls, returns, varargs save areas, `musttail`/tail calls, swifterror, sret demotion, and several ABI corner cases.
- Important symbols: `AArch64IncomingValueAssigner` / `AArch64OutgoingValueAssigner` adapt LLVM CC assignment to AArch64 quirks; `IncomingArgHandler`, `FormalArgHandler`, `CallReturnHandler`, and `OutgoingArgHandler` perform the actual register/stack moves; helpers like `applyStackPassedSmallTypeDAGHack`, `saveVarArgRegisters`, `handleMustTailForwardedRegisters`, `getCallOpcode`, and tail-call eligibility functions encode target-specific ABI policy.
- Dependencies span nearly every codegen layer involved in ABI lowering: calling-convention machinery, `MachineIRBuilder`, `MachineFrameInfo`, `MachineMemOperand`, `TargetRegisterInfo`, ObjC ARC utilities, AArch64 subtarget/function-info/register-info/SME attributes, and `AArch64GISelUtils` for pointer-auth discriminator extraction.
- Integration role: this is the GlobalISel ABI boundary for AArch64. It decides when GISel can stay in control versus `fallBackToDAGISel`, emits target call/return pseudos/opcodes, and records stack-area metadata in `AArch64FunctionInfo` for later frame/tail-call handling.
- Risks/study notes: the file contains many behavior-preserving compatibility hacks with SelectionDAG, especially for small integer stack passing and tail-call reuse of argument space; review Windows Arm64EC, varargs, scalable types/SVE, SME state, pointer authentication, and weak-linkage tail-call restrictions carefully because they all intentionally force fallback or special lowering paths.
