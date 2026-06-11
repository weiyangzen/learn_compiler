# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.h

Source group: `group-006434-748109bb56b7`
Grouped report: `Docs/researches/groups/group-006434-748109bb56b7_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUISelLowering.h`
Purpose: declaration of the shared AMDGPU `TargetLowering` subclass. It defines the lowering/combine API surface, the helper taxonomy used by the `.cpp`, and the override points expected by generic LLVM DAG/GlobalISel infrastructure and AMDGPU subclasses.

Important symbols/configuration:
- `class AMDGPUTargetLowering : public TargetLowering`: central interface object for AMDGPU DAG lowering.
- `const AMDGPUSubtarget *Subtarget`: per-instance subtarget handle used throughout legality/profitability decisions.
- Static helpers `numBitsUnsigned` / `numBitsSigned`: shared bit-width queries used by multiply/divide combines.
- Large protected helper families mirror the implementation:
  - vector/legalization: `LowerEXTRACT_SUBVECTOR`, `LowerCONCAT_VECTORS`, `SplitVectorLoad/Store`, `WidenOrSplitVectorLoad`
  - FP math: `LowerFLOG2`, `LowerFLOGCommon`, `lowerFEXP*`, `LowerFTRUNC`, `LowerFROUND`, `LowerF64ToF16Safe`
  - int/FP conversion: `LowerINT_TO_FP32/64`, `LowerFP_TO_INT64`, `LowerFP_TO_INT_SAT`
  - DAG combine helpers: `perform*Combine`, `foldFreeOpFromSelect`, `getConstantNegateCost`
  - ABI/input helpers: `analyzeFormalArgumentsCompute`, `CreateLiveInRegister`, `loadStackInputValue`, `loadInputValue`
- Public override surface includes `LowerOperation`, `PerformDAGCombine`, `ReplaceNodeResults`, known-bits/sign-bits hooks, NaN/undef reasoning hooks, atomics policy, calling-convention selection, and reciprocal/sqrt estimate hooks.
- `ImplicitParameter` enum plus `getImplicitParameterOffset(...)`: explicit API for kernel implicit-arg layout.
- `virtual SDNode *PostISelFolding(...) const = 0;`: subclass-required post-instruction-selection fold hook.

Dependencies:
- Directly depends on LLVM lowering interfaces: `CallingConvLower.h`, `TargetLowering.h`.
- Forward-declares AMDGPU-specific collaborators: `AMDGPUMachineFunctionInfo`, `AMDGPUSubtarget`, `ArgDescriptor`.
- The signatures show coupling to SelectionDAG, MachineInstr/MRI, KnownBits, denormal/NaN reasoning, and calling-convention machinery.

Integration role:
- Serves as the contract between generic LLVM lowering and AMDGPU-specific lowering logic implemented in the `.cpp`.
- Also serves as the base class that concrete AMDGPU backends extend, chiefly via `PostISelFolding` and potentially `LowerGlobalAddress`.
- Encodes which target hooks AMDGPU actively customizes: legality, profitability, DAG combines, ABI lowering, atomic casting policy, and target reasoning for demanded bits/sign bits/NaN.

Risks:
- The API surface is broad and tightly coupled to LLVM internals; small signature/semantic changes in LLVM lowering infrastructure can ripple widely here.
- Many helpers are declared `protected` and interdependent, so invariants live mostly in implementation rather than type structure.
- The header exposes several target-specific reasoning hooks (`isKnownNeverNaNForTargetNode`, `canCreateUndefOrPoisonForTargetNode`, sign-bit/known-bit hooks) where subtle mismatches with `.cpp` behavior would silently affect optimizations.

Study notes:
- Treat this file as a map of the `.cpp`: helper names are grouped by concern and make the implementation easier to navigate.
- The most important architectural points are the override set, `ImplicitParameter` layout helpers, and the required subclass hook `PostISelFolding`.
- When reading behavior in the implementation, check whether the helper is part of generic lowering entrypoints, DAG combine callbacks, or target-analysis hooks; this header makes that separation clear.
