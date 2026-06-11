# Research: sources/llvm-project/clang/lib/Sema/SemaCUDA.cpp

Source group: `group-004965-1d841b651c4a`
Grouped report: `Docs/researches/groups/group-004965-1d841b651c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaCUDA.cpp`

Purpose: CUDA/HIP semantic analysis for function/variable target classification, kernel launch configuration calls, host/device call legality, implicit attribute inference, and device-side initializer restrictions.

Important symbols:
- `IdentifyTarget` overloads classify parsed attrs, `FunctionDecl`, and `VarDecl` into CUDA host/device/global/host-device or variable placement categories.
- `ActOnExecConfigExpr` lowers `<<<...>>>` launch config syntax into runtime helper calls, with a separate device-side kernel-launch path that synthesizes placeholder arguments and defaulted launch parameters.
- `IdentifyPreference` encodes the host/device/global call-compatibility matrix and drives later diagnostics.
- `checkAllowedInitializer` and `HasAllowedCUDADeviceStaticInitializer` enforce CUDA rules for `__device__`, `__constant__`, and `__shared__` initializers and destructors.
- `maybeAddHostDeviceAttrs`, `MaybeAddConstantAttr`, `SetLambdaAttrs`, and `inferTargetForImplicitSpecialMember` implement implicit attribute propagation/inference.
- `CheckCall` is the central call-site validator; it defers or emits diagnostics depending on emission status and caller/callee target pairing.
- `CheckLambdaCapture` records deferred errors for reference captures crossing host/device boundaries.

Dependencies and integration:
- Hooks into many Sema subsystems: overload resolution, special-member lookup, template instantiation, emission-status tracking, deferred diagnostics, ASTContext caches/sets for CUDA bookkeeping.
- Depends heavily on `LangOptions` toggles such as `CUDAIsDevice`, `HIP`, `GPURelocatableDeviceCode`, `HIPStdPar`, `OffloadImplicitHostDeviceTemplates`, and `CUDAHostDeviceConstexpr`.
- Uses target-specific runtime decl lookup from `ASTContext` for helper names like `cudaConfigureCall`, `cudaLaunchDevice`, and `cudaGetParameterBuffer`.

Risks / edge cases:
- Behavior changes materially by compilation mode: host vs device pass, HIP vs CUDA, RDC on/off, and implicit HD functions. Many branches exist solely to avoid false positives in deferred-emission scenarios.
- `inferTargetForImplicitSpecialMember` can mark members with `CUDAInvalidTargetAttr` when base/field special members conflict; this is a fragile area because it depends on lookup results and template-instantiation context.
- Device-side kernel launch in HD functions is gated by both RDC and HIP restrictions; a wrong condition here changes accepted ASTs.
- `checkAllowedInitializer` mixes semantic legality, constant evaluation, and destructor emptiness rules; that path is important for ABI/runtime correctness of global device objects.

Study notes:
- The file is organized around target classification first, then enforcement.
- `IdentifyPreference` is the conceptual center; most later behavior reduces to that table.
- The deferred-diagnostic design matters: many “wrong-side” calls are tolerated in AST form until emission proves the path is real.
