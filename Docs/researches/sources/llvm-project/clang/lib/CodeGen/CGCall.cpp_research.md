# Research: sources/llvm-project/clang/lib/CodeGen/CGCall.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGCall.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGCall.cpp/chunk-90130f5e7c6c-00001-of-00002_research.md` |
| 2 | 262144-265751 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGCall.cpp/chunk-90130f5e7c6c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-90130f5e7c6c-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGCall.cpp`

**Purpose**

This chunk implements much of Clang CodeGen’s call ABI lowering: it converts Clang function/method declarations, call expressions, return types, parameter metadata, and target calling-convention rules into `CGFunctionInfo`, LLVM `FunctionType`, LLVM call arguments, function attributes, and prologue/epilogue IR. The visible code covers arrangement of C/C++/ObjC/block/builtin/kernel calls, ABI argument expansion/coercion, function attribute construction, parameter prologue lowering, return epilogue lowering, and the first large part of actual call emission.

**Important symbols and configuration**

- `CodeGenTypes::ClangCallConvToLLVMCallConv` maps Clang `CallingConv` values to LLVM calling conventions, including x86, AArch64, ARM AAPCS, SPIR, Swift, M68k, Preserve*, and RISC-V vector/VLS conventions.
- `DeriveThisType`, `GetFormalType`, `GetReturnType` normalize C++ method receiver and function prototype types for ABI code.
- `arrange*` family builds `CGFunctionInfo` for many call surfaces:
  - `arrangeFreeFunctionType`, `arrangeFunctionDeclaration`, `arrangeGlobalDeclaration`
  - `arrangeCXXMethodDeclaration`, `arrangeCXXStructorDeclaration`, `arrangeCXXConstructorCall`, `arrangeCXXMethodCall`
  - `arrangeObjCMethodDeclaration`, `arrangeObjCMessageSendSignature`
  - `arrangeBlockFunctionCall`, `arrangeBuiltinFunctionCall`, `arrangeDeviceKernelCallerDeclaration`
- `setCUDAKernelCallingConvention` and OpenCL kernel stub handling mutate canonical function types through `TargetCodeGenInfo`.
- `CodeGenTypes::arrangeLLVMFunctionInfo` is the central cache and ABI computation point. It profiles signatures into `FunctionInfos`, creates `CGFunctionInfo`, then dispatches ABI classification to SPIR kernel, Swift ABI, LLVM ABI lowering library, or target `ABIInfo`.
- `CodeGenModule::computeABIInfoUsingLib` bridges Clang `CGFunctionInfo` to `llvm::abi::FunctionInfo`, then converts `llvm::abi::ArgInfo` back with `convertABIArgInfo`.
- `CGFunctionInfo::create` allocates and initializes the ABI signature object, including calling convention flags, ext parameter info, required arguments, return type, and argument types.
- `TypeExpansion` hierarchy plus `getTypeExpansion`, `getExpansionSize`, `getExpandedTypes`, `ExpandTypeFromArgs`, and `ExpandTypeToArgs` implement ABIArgInfo `Expand` lowering for arrays, records, bases, fields, unions, and complex values.
- Coercion helpers include `CreateCoercedLoad`, `CreateCoercedStore`, `CoerceIntOrPtrToIntOrPtr`, `CoerceScalableToFixed`, PFP-specific load/store helpers, and struct-pointer diving via `EnterStructPointerForCoercedAccess`.
- `ClangToLLVMArgMapping` maps each Clang ABI argument to one or more LLVM IR parameters, including padding, `sret`, `inalloca`, flattened structs, expanded records, and `CoerceAndExpand`.
- `CodeGenTypes::GetFunctionType` builds LLVM function types from ABI-classified return/argument info.
- Attribute construction is centralized in `CodeGenModule::ConstructAttributeList`, supported by helpers for default target attributes, no-builtin attributes, no-undef decisions, nofpclass, OpenMP assumes, denormal modes, branch protection, SME/ZA/ZT0 attributes, and pointer/reference attributes.
- `EmitFunctionProlog` lowers incoming LLVM IR arguments into local parameter storage or direct values, handling indirect args, `inalloca`, `swifterror`, promoted K&R params, expanded args, target-specific coercions, and callee-destroyed cleanup order.
- `EmitFunctionEpilog` lowers return storage into the ABI result form, including indirect returns, direct/coerced returns, `CoerceAndExpand`, ARC autorelease, CMSE padding clearing, return-value sanitizer checks, and final `ret`.
- `EmitCallArgs`, `EmitCallArg`, writeback helpers, and `EmitCall` prepare outgoing call arguments, including ObjC copy-restore, HLSL out args, inalloca, byval/indirect temporaries, Swift error writeback, musttail checks, operand bundles, attributes, convergence tokens, KCFI, pointer authentication, and call/invoke selection.

**Dependencies**

This file is tightly coupled to Clang CodeGen internals: `CGCall.h`, `ABIInfo.h`, `CGCXXABI.h`, `CodeGenFunction.h`, `CodeGenModule.h`, `CGRecordLayout.h`, `CGBlocks.h`, `CGCleanup.h`, `CGDebugInfo.h`, `CodeGenPGO.h`, and target-specific codegen hooks.

It also depends heavily on Clang AST and semantic types: `FunctionDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `ObjCMethodDecl`, `FunctionProtoType`, `FunctionNoProtoType`, `RecordDecl`, `FieldDecl`, `QualType`, attributes such as `NoReturnAttr`, `NoBuiltinAttr`, `PassObjectSizeAttr`, `RISCVVLSCCAttr`, `DeviceKernelAttr`, `CmseNSEntryAttr`, and many ABI/calling-convention attributes.

LLVM dependencies are IR construction and ABI metadata: `llvm::FunctionType`, `llvm::CallBase`, `llvm::AttributeList`, `llvm::AttrBuilder`, `llvm::CallingConv`, `llvm::DataLayout`, `llvm::FunctionCallee`, vector types, intrinsics, operand bundles, memory effects, assumptions, and the newer `llvm::abi` lowering library.

**Integration role**

This chunk is a bridge between Clang’s semantic function model and LLVM’s ABI-visible IR. The `arrange*` APIs produce reusable ABI descriptions, `GetFunctionType` converts those descriptions to LLVM function types, `ConstructAttributeList` adds target/frontend/declaration attributes, `EmitFunctionProlog` adapts incoming IR arguments to Clang-local values, `EmitFunctionEpilog` adapts Clang return storage back to ABI form, and `EmitCall` adapts outgoing Clang call arguments to LLVM call/invoke instructions.

It is also a major integration point for target ABIs: C++ ABI hooks decide `this`, constructor/destructor signatures, return conventions, inalloca, and argument destruction; `TargetCodeGenInfo` contributes kernel calling conventions, ABI diagnostics, branch/pointer-auth attributes, and target-specific calling conventions.

**Risks and sharp edges**

- Signature arrangement is cached by `CGFunctionInfo::Profile`; any missing field in the profile would risk ABI info reuse for incompatible calls.
- `paramInfos` must stay exactly aligned with expanded/implicit arguments, especially with `pass_object_size`, HLSL out/inout, Swift ABI parameters, and ABI-specific constructor/destructor prefix/suffix args.
- Many code paths depend on exact agreement between `ClangToLLVMArgMapping`, `GetFunctionType`, `EmitFunctionProlog`, and `EmitCall`; a mismatch can produce invalid IR or ABI-incompatible calls.
- Coercion through memory, struct flattening, scalable/fixed vector conversion, and endian-sensitive integer coercion are all ABI-sensitive and target-sensitive.
- `inalloca` handling uses placeholders and deferred replacement; ordering and lifetime are fragile.
- Attribute logic mixes defaults, declaration attributes, call-site attributes, sanitizer behavior, and ABI attributes. Incorrect placement can change optimizer assumptions, exception behavior, or memory effects.
- `noundef`, `nonnull`, `dereferenceable`, `byval`, `dead_on_return`, and `noalias` decisions can create miscompiles if applied to types with padding, nullable semantics, aliasing, or callee-visible writes.
- ARC fused autorelease and self-retain removal rely on local IR shape and ordering.
- CMSE padding clearing is endian/layout-sensitive and only clears bits identified from visible record/array layout logic.
- The chunk ends mid-`EmitCall` return handling, so later cleanup/finalization behavior is not visible here.

**Study notes**

Read this file around the lifecycle of one call: `EmitCallArgs` builds `CallArgList`, `arrange*` produces `CGFunctionInfo`, `GetFunctionType` computes LLVM IR signature, `ConstructAttributeList` computes attributes, `EmitCall` creates the call/invoke, and `EmitFunctionProlog`/`EmitFunctionEpilog` perform the matching callee-side lowering.

For ABI work, focus first on `ABIArgInfo` kinds: `Direct`, `Extend`, `Indirect`, `IndirectAliased`, `InAlloca`, `Ignore`, `Expand`, `CoerceAndExpand`, and `TargetSpecific`. Most complexity in this chunk is ensuring every kind is handled consistently on both caller and callee sides.

### Chunk 2: `chunk-90130f5e7c6c-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGCall.cpp`

This chunk covers the tail of call emission return handling, callee preparation for virtual calls, vararg extraction, and a small RAII helper for debug-location suppression.

Important symbols and behavior:

- `CodeGenFunction::EmitCall` return path handles `ABIArgInfo::TargetSpecific` by computing a destination address, asking target ABI code to store the coerced call result via `CGM.getABIInfo().createCoercedStore(...)`, then converting the temporary/addressed value back to an `RValue`.
- Return ABI kinds `Expand` and `IndirectAliased` are rejected for return values with `llvm_unreachable`.
- After call result materialization, scalar returns may emit assumptions for `assume_aligned` and `alloc_align` attributes through `AssumeAlignedAttrEmitter` and `AllocAlignAttrEmitter`.
- `CallLifetimeEndAfterCall` entries are emitted manually after the call, reusing cleanup-style logic without the full cleanup mechanism.
- Nontrivial C struct return values may get a destroy cleanup pushed when the return slot is not externally destructed.
- Debug info integration emits callee function declaration metadata for call-site debug info when enabled and not suppressed by `NoDebugAttr`, and records virtual call target information.
- `CGCallee::prepareConcreteCallee` resolves virtual callees through `CGM.getCXXABI().getVirtualFunctionPointer(...)`; non-virtual callees are returned unchanged.
- `CodeGenFunction::EmitVAArg` selects Microsoft or platform varargs handling, emits variably modified type metadata if needed, then delegates actual ABI lowering to `CGM.getABIInfo()`.
- `DisableDebugLocationUpdates` disables debug info updates in its constructor and restores them in its destructor.

Dependencies visible in this chunk:

- LLVM IR/call infrastructure: `llvm_unreachable`, `llvm::CallBase`-like `CI`, `llvm::DINode`.
- Clang CodeGen abstractions: `CodeGenFunction`, `CodeGenModule`, `CGCallee`, `RValue`, `Address`, `AggValueSlot`, `ABIArgInfo`, `CGDebugInfo`.
- ABI hooks: `CGM.getABIInfo()`, `CGM.getCXXABI()`.
- AST/debug inputs: `QualType`, `GlobalDecl`, `FunctionArgList`, `CallExpr`, `VAArgExpr`, `NoDebugAttr`.

Integration role:

- This is a central boundary between AST-level call semantics and target ABI-specific LLVM IR generation.
- It lets target ABI implementations control return-value coercion and varargs lowering while keeping common call lifecycle, cleanup, and debug-info behavior in `CGCall.cpp`.
- It also bridges frontend C++ virtual dispatch representation into concrete callable LLVM values before call emission.

Risks and edge cases:

- `TargetSpecific` return handling must keep `DestPtr`, `StorePtr`, volatility, and temporary allocation consistent; an invalid destination triggers a nonvolatile temp fallback.
- Incorrect ABI classification reaching `Expand` or `IndirectAliased` for returns is treated as an internal compiler error.
- Debug call-site metadata construction builds a temporary `CodeGenFunction`; mismatches between `CalleeDecl`, `CalleeGlobalDecl`, result type, and argument list could affect debug info quality.
- Varargs correctness depends entirely on selecting the right ABI path, especially for Microsoft ABI vs platform default ABI.
- `DisableDebugLocationUpdates` assumes disable/enable calls are balanced and safe under nesting according to surrounding implementation not shown here.

Study notes:

- Read this chunk as late-stage call cleanup and metadata plumbing, not initial call construction.
- The important pattern is delegation: target-specific ABI work is pushed into `ABIInfo`, C++ dispatch into `CXXABI`, and debug metadata into `CGDebugInfo`.
- The visible code is defensive around invalid ABI states using `llvm_unreachable`, indicating earlier ABI classification is expected to guarantee valid cases.
