# Research: sources/llvm-project/clang/lib/CodeGen/TargetInfo.cpp

Source group: `group-004895-086a0e8b443e`
Grouped report: `Docs/researches/groups/group-004895-086a0e8b443e_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetInfo.cpp`
Purpose: provides default implementations for target-codegen hooks declared in `TargetInfo.h`, including unwind sizing, library option formatting, kernel wrapper generation, sync scope IDs, and attribute initialization for branch protection and pointer authentication.

Important symbols/configuration:
- `ABIArgInfo::dump()`: debug printer for ABI classification state; enumerates `ABIArgInfo` kinds and attached coercion/alignment metadata.
- `TargetCodeGenInfo`: owns an `ABIInfo` instance and exposes default target hooks.
- `getSizeOfUnwindException()`: returns 64/48 bytes under SEH depending on pointer size, otherwise 32 bytes.
- `isNoProtoCallVariadic()`: default `false`.
- `getDependentLibraryOption()`: default linker flag is `-l<lib>`.
- `getDeviceKernelCallingConv()` / `setOCLKernelStubCallingConvention()`: default device-kernel behavior for OpenCL is ordinary C calling convention with adjusted function type.
- `getNullPointer()`, `getGlobalVarAddressSpace()`, `getLLVMSyncScopeStr()` and `getLLVMSyncScopeID()`: baseline target defaults.
- `addStackProbeTargetAttributes()`: emits `"stack-probe-size"` / `"no-stack-arg-probe"` function attrs from `CodeGenOptions`.
- `createEnqueuedBlockKernel()`: builds a wrapper kernel function around a block invoke function, preserving default attrs and kernel CC.
- Static attribute helpers: `setBranchProtectionFnAttributes`, `initBranchProtectionFnAttributes`, `setPointerAuthFnAttributes`, `initPointerAuthFnAttributes`.

Dependencies:
- `TargetInfo.h`, `ABIInfo.h`, `ABIInfoImpl.h`, `CodeGenFunction.h`, `CGFunctionInfo.h`.
- LLVM function/type/attribute APIs.

Integration role:
- Central default implementation layer used by all target-specific `TargetCodeGenInfo` subclasses.
- Supplies behavior when a target file does not override a hook.
- Also exposes reusable static helpers for per-function security attributes.

Risks:
- The defaults are intentionally conservative; targets that need custom sync scopes, pointer null semantics, or linker flags must override or they will get generic behavior.
- `createEnqueuedBlockKernel()` is minimal and explicitly notes missing target attribute setup.
- `getSizeOfUnwindException()` is documented as platform-dependent rather than formally derived.

Study notes:
- This file is the baseline contract implementation for `TargetInfo.h`.
- The key distinction is between per-target ABI classification (`ABIInfo`) and broader target-codegen policy (`TargetCodeGenInfo`).
