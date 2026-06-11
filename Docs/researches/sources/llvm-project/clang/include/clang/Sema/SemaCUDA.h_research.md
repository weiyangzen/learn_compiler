# Research: sources/llvm-project/clang/include/clang/Sema/SemaCUDA.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaCUDA.h`
- Purpose: CUDA/HIP semantic analysis layer for host/device targeting, deferred wrong-side call diagnostics, lambda/device attribute inference, launch syntax, and target-aware overload resolution.
- Important symbols: `DiagIfDeviceCode`, `DiagIfHostCode`, `IdentifyTarget` overloads, `CUDAVariableTarget`, `CUDAFunctionPreference`, `CheckCall`, `maybeAddHostDeviceAttrs`, `SetLambdaAttrs`, `inferTargetForImplicitSpecialMember`, and launch-helper name getters.
- State/dependencies: stores `LocsWithCUDACallDiags`, inverse call graph `DeviceKnownEmittedFns`, current global CUDA context `CurCUDATargetCtx`, and `ForceHostDeviceDepth`; extends hashing through a `DenseMapInfo` specialization for `FunctionDeclAndLoc`.
- Integration role: this module bridges parse-time attributes, semantic legality, and codegen reachability; it is where CUDA’s “allowed if never emitted” rule is modeled.
- Risks/study notes: the deferred-diagnostic model is subtle and correctness depends on stable canonical declarations plus call-site locations; duplicated host/device inference across normal functions, globals, lambdas, and implicit special members is an area to study carefully.
