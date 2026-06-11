# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.cpp

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for AMDGPU, covering kernels, shaders, fixed-ABI device functions, tail calls, whole-wave functions, and chain-call intrinsics.
- Important symbols/config:
  - Helper handlers: `AMDGPUOutgoingValueHandler`, `AMDGPUIncomingArgHandler`, `FormalArgHandler`, `CallReturnHandler`, `AMDGPUOutgoingArgHandler`.
  - Returns: `canLowerReturn`, `lowerReturnVal`, `lowerReturn`, `addOriginalExecToReturn`.
  - Formal args: `lowerFormalArgumentsKernel`, `lowerFormalArguments`, `lowerParameterPtr`, `lowerParameter`, `allocateHSAUserSGPRs`.
  - Call lowering: `passSpecialInputs`, `handleImplicitCallArguments`, `isEligibleForTailCallOptimization`, `lowerTailCall`, `lowerChainCall`, `lowerCall`, `getCallOpcode`, `addCallTargetOperands`.
- Dependencies: GlobalISel `CallLowering`, `SITargetLowering`, `SIMachineFunctionInfo`, `SIRegisterInfo`, `AMDGPUFunctionArgInfo`, `AMDGPULegalizerInfo`, AMDGPU intrinsics like `amdgcn_readfirstlane`.
- Integration role: this is the ABI bridge from generic IR call semantics to AMDGPU machine conventions, including explicit register assignment, stack object setup, implicit SGPR/VGPR input passing, and target-specific call opcodes.
- Risks:
  - Varargs are explicitly unsupported in normal call lowering.
  - Tail-call eligibility is strict: no indirect tail calls, register-preservation/calling-convention compatibility must hold, and stack argument fit is checked.
  - Kernel formal lowering currently rejects hidden-argument preload handling.
  - `readfirstlane` fixups for SGPR ABI correctness can introduce extra traffic when values temporarily reside in VGPRs.
  - Chain-call handling is specialized and flag-sensitive, especially dynamic VGPR mode.
- Study notes: follow the major split first: kernel formals vs non-kernel formals, then ordinary call vs tail call vs chain call. `CCState`/`CCAssignFn` drive most placement decisions.
