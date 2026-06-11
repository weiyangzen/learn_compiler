# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp

Source group: `group-006434-748109bb56b7`
Grouped report: `Docs/researches/groups/group-006434-748109bb56b7_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.cpp`
Purpose: core SelectionDAG lowering/combining implementation for the shared AMDGPU backend `TargetLowering`. It defines legalization policy in the constructor, custom lowers unsupported/legalized IR/DAG ops into AMDGPU-specific DAG nodes, and adds AMDGPU-specific DAG combines, known-bits reasoning, and calling-convention handling.

Important symbols/configuration:
- `AMDGPUBypassSlowDiv`: command-line knob enabling `addBypassSlowDiv(64, 32)` to avoid huge 64-bit divide expansion for dynamic 32-bit-like values.
- Constructor: the dominant configuration point. It marks many loads/stores/atomics as `Promote`, `Expand`, `Legal`, or `Custom`; enables DAG combines; sets memcpy/memset lowering behavior; sets atomic/div/FP width limits; and tunes scheduler/alias-depth heuristics.
- Lowering entrypoints: `LowerOperation`, `ReplaceNodeResults`, `LowerCall`, `LowerReturn`, `LowerDYNAMIC_STACKALLOC`, `LowerGlobalAddress`.
- Math lowering: `LowerFLOG2`, `LowerFLOGCommon`, `lowerFEXP`, `lowerFEXPF64`, `LowerFCEIL`, `LowerFTRUNC`, `LowerFROUND`, `LowerFFLOOR`, `LowerFRINT`, `LowerFNEARBYINT`.
- Integer/division lowering: `LowerUDIVREM`, `LowerSDIVREM`, `LowerDIVREM24`, `LowerUDIVREM64`, `LowerINT_TO_FP32/64`, `LowerFP_TO_INT64`, `LowerFP_TO_FP16`, `LowerF64ToF16Safe`.
- Vector/legalization helpers: `LowerCONCAT_VECTORS`, `LowerEXTRACT_SUBVECTOR`, `SplitVectorLoad/Store`, `WidenOrSplitVectorLoad`, `split64BitValue`, `splitVector`.
- DAG combine hooks: `PerformDAGCombine` plus targeted helpers like `performMulCombine`, `performSelectCombine`, `performFNegCombine`, `performLoadCombine`, `performStoreCombine`.

Dependencies:
- Backend-specific state/types: `AMDGPUSubtarget`, `AMDGPUMachineFunctionInfo`, `SIMachineFunctionInfo`, `AMDGPUInstrInfo`, `AMDGPUSelectionDAGInfo`, `AMDGPUISD::*`, `AMDGPUAS::*`.
- LLVM lowering/analysis infrastructure: `TargetLowering`, `SelectionDAG`, `KnownBits`, `GISelValueTracking`, `CCState`, `MachineFrameInfo`, `MachineMemOperand`.
- ABI/calling-convention tables: `AMDGPUGenCallingConv.inc`.
- AMDGPU intrinsics and diagnostics: `IntrinsicsAMDGPU.h`, `DiagnosticInfoUnsupported`.

Integration role:
- This is the shared lowering layer used by AMDGPU targets before target-specific subclasses add post-isel behavior.
- It translates generic LLVM DAG operations into AMDGPU-friendly forms and encodes target profitability rules: source modifiers, 24-bit multiplies, scalar vs vector memory behavior, LDS/global-address handling, denormal-sensitive transcendental lowering, and AMDGPU calling conventions.
- It also participates in post-legalization reasoning via `computeKnownBitsForTargetNode`, `ComputeNumSignBitsForTargetNode`, `isKnownNeverNaNForTargetNode`, and GlobalISel sign-bit tracking.

Risks:
- Very table-driven/manual constructor setup: legality changes are easy to miss or make inconsistent across load/store/atomic/vector forms.
- Fast-math/denormal/NaN behavior is subtle; many transforms are guarded by flags or subtarget modes, so regressions can be numerical rather than structural.
- Division and conversion paths contain multiple architecture splits (`GCN` vs `r600`, legal `f16`, fast FMA, denorm mode); test coverage needs to hit those branches.
- Unsupported behaviors degrade to diagnostics plus poison/traps (`LowerCall`, non-kernel LDS globals, dynamic alloca), which is safe for compile-time signaling but easy to overlook in control-flow review.
- Visible maintenance smell: some repeated/manual entries and at least one duplicate-looking trunc-store setup (`v16i64` to `v16i8` appears twice), suggesting this file is prone to drift.

Study notes:
- Start with the constructor; it defines what reaches custom lowering versus generic legalization.
- Then trace `LowerOperation` and `PerformDAGCombine`; those are the two main dispatch hubs.
- For ABI work, read `analyzeFormalArgumentsCompute`, `CCAssignFnForCall/Return`, and stack/live-in helpers together.
- For math behavior, read the denormal helpers (`needsDenormHandlingF32`, `getScaledLogInput`, `getIsFinite`) before the log/exp lowerers.
- For codegen-quality tuning, the most backend-specific profitability logic lives in select/fneg/mul/shift combines.
