# Research: sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp/chunk-c43691efbfa9-00001-of-00002_research.md` |
| 2 | 262144-287317 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp/chunk-c43691efbfa9-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c43691efbfa9-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`

Partial view of Clang CodeGen’s builtin lowering implementation. This file translates Clang builtin calls into LLVM IR, LLVM intrinsics, runtime calls, inline asm, atomics, sanitizer checks, target-specific hooks, and libcalls.

**Purpose and Integration Role**

- Central dispatcher: `CodeGenFunction::EmitBuiltinExpr(...)` handles many generic, C/C++, GNU, MSVC, OpenCL, sanitizer, memory, atomic, FP, vector, matrix, coroutine, and target-adjacent builtins.
- Target dispatch: `EmitTargetBuiltinExpr(...)` routes architecture-specific builtins to emitters such as `EmitX86BuiltinExpr`, `EmitAArch64BuiltinExpr`, `EmitRISCVBuiltinExpr`, `EmitAMDGPUBuiltinExpr`, etc.
- Library fallback: `CodeGenModule::getBuiltinLibFunction(...)` maps builtin IDs to libcalls, with special PPC64 IEEE128 and AIX long-double naming behavior.
- Runtime integration appears through `CreateRuntimeFunction`, OpenCL helper calls, Objective-C runtime hooks, C++ ABI hooks, MSVC CRT setjmp handling, sanitizer emission, and LLVM intrinsic lookup via `CGM.getIntrinsic`.

**Important Symbols and Helpers**

- `shouldEmitBuiltinAsIR(...)`: decides whether selected math builtins like `logb`/`scalbn` should be emitted as IR when libcalls are unavailable and errno/exceptions are disabled.
- `initializeAlloca(...)`: applies trivial auto-var initialization to builtin dynamic allocas using zero or pattern memset, annotated as `"auto-init"`.
- Atomic helpers:
  - `CheckAtomicAlignment(...)` warns on misaligned sync operations and upgrades assumed alignment.
  - `MakeBinaryAtomicValue(...)`, `EmitBinaryAtomicPost(...)`, `MakeAtomicCmpXchgValue(...)`.
  - MSVC-specific variants: `EmitAtomicCmpXchgForMSIntrin(...)`, `EmitAtomicCmpXchg128ForMSIntrin(...)`, `EmitAtomicIncrementValue(...)`, `EmitAtomicDecrementValue(...)`.
- FP intrinsic helpers:
  - `emitUnaryMaybeConstrainedFPBuiltin`, `emitBinaryMaybeConstrainedFPBuiltin`, `emitTernaryMaybeConstrainedFPBuiltin`.
  - These respect constrained FP mode through `CGFPOptionsRAII` and `Builder.getIsFPConstrained()`.
- Object-size support:
  - `emitBuiltinObjectSize`, `evaluateOrEmitBuiltinObjectSize`.
  - Dynamic object size has special support for `counted_by` flexible array members and counted pointer fields via `emitCountedBySize`, `emitCountedByMemberSize`, `emitCountedByPointerSize`.
- Bit operations:
  - `EmitBitCountExpr`, `EmitCheckedArgForBuiltin`, stdc bit builtins, rotates via `emitRotate`, bswap/bitreverse, popcount, clz/ctz, ffs/parity.
- OS log:
  - `generateBuiltinOSLogHelperFunction(...)` builds a linkonce ODR helper that lays out an OS log buffer.
  - `emitBuiltinOSLogFormat(...)` computes layout, handles ARC lifetime extension, and calls the helper.
- Overflow builtins:
  - `EmitOverflowIntrinsic(...)`.
  - Generic and specialized lowering for `__builtin_*_overflow`, including mixed-sign multiply and unsigned multiply with signed result.
- Memory builtins lower to IR memory operations:
  - `memcpy`, `memmove`, `memset`, inline variants, checked `_chk` folds, `bcopy`, `bzero`, `mempcpy`, Objective-C collectable memmove.
- ABI/binary-tooling-relevant builtins:
  - return/frame/stack address, DWARF CFA/register table helpers, EH return, setjmp/longjmp, pointer authentication, vtable pointer access, trap/debugtrap/verbose trap, `__builtin_function_start`.

**Dependencies Visible in This Chunk**

- Clang CodeGen internals: `CodeGenFunction`, `CodeGenModule`, `CGBuilder`, `CGCallee`, `CGFunctionInfo`, `ABIArgInfo`, `TargetCodeGenInfo`, `CGOpenCLRuntime`, `CGObjCRuntime`, `CGCXXABI`, `ConstantEmitter`.
- AST/Sema data: `CallExpr`, `FunctionDecl`, `Builtin::Context`, `QualType`, `RecordDecl`, `FieldDecl`, `PassObjectSizeAttr`, `CountAttributedType`, `StrictFlexArraysLevel`.
- LLVM IR APIs: `IRBuilder`, `Intrinsic`, `Function`, `FunctionType`, `InlineAsm`, `AtomicRMWInst`, `AtomicOrdering`, `MatrixBuilder`, metadata/TBAA, constrained FP calls.
- Target and ABI config: `llvm::Triple`, target long-double format, address spaces, data layout, OpenCL address spaces, sanitizer options.

**Configuration and Behavioral Gates**

- FP lowering depends on `MathErrno`, constrained FP state, exception mode, `OptimizeNoneAttr`, optimization level, and stored FP features.
- PPC64 IEEE quad long double mutates selected `long double` math builtins to `f128` variants.
- Asm labels disable specialized builtin lowering by setting `BuiltinIDIfNoAsmLabel` to `0`.
- Sanitizer behavior affects builtin argument checks, assume checks, alignment checks, and signed-overflow handling.
- Target OS/arch changes lowering for MSVCRT `setjmp`, MSVC wide memory functions, `__fastfail`, OpenCL, pointer authentication, and target-specific builtin dispatch.
- Dynamic object size special handling is gated by `IsDynamic`.

**Risks and Sharp Edges**

- Huge switch-based dispatcher: adding a builtin risks incorrect interaction with asm-label suppression, FP constrained mode, sanitizer checks, or target-specific behavior.
- Atomic lowering is alignment-sensitive; `CheckAtomicAlignment` may silently strengthen IR alignment after warning, which affects generated code assumptions.
- Several paths intentionally fall back by `break`, relying on later generic libcall handling not visible in this chunk.
- `counted_by` object-size logic is complex and tightly coupled to AST shape; side-effecting indices and unsupported expression forms fall back conservatively.
- MSVC intrinsics encode ABI quirks directly, including volatile atomics, argument order swaps for cmpxchg, and special 128-bit compare-exchange alignment.
- Some comments mark incomplete strict-FP support, e.g. constrained `sincos`, `modf`, `exp10`, and SNaN behavior in classification helpers.
- Inline asm use for x86 bit-test and `__fastfail` is architecture-specific and constraint-sensitive.
- OpenCL enqueue and pipe lowering hardcodes runtime function names/signatures in this visible portion.

**Study Notes**

- Start with `EmitBuiltinExpr`: it is the main map from `Builtin::BI...` IDs to IR behavior.
- Builtins often prefer LLVM intrinsics when semantics are pure or optimizer-relevant, and runtime/libcalls when ABI/runtime behavior matters.
- Many helpers preserve C/C++ frontend semantics explicitly: side effects, volatile, ARC lifetimes, errno, FP exceptions, sanitizer diagnostics, address spaces, and ABI-passed object sizes.
- For compiler-backend study, trace one family end to end: memory builtins, atomics, FP math, object size, or bit operations. Each shows a different pattern of lowering from AST-level builtin to LLVM IR.

### Chunk 2: `chunk-c43691efbfa9-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.cpp`

This chunk is the tail of Clang builtin lowering in `CodeGenFunction`, plus helper lowering for alignment builtins. It translates selected Clang builtin calls into LLVM IR, runtime calls, target intrinsics, or fallback library calls.

**Purpose and Integration Role**

The visible code sits inside builtin dispatch, handling special builtins before falling through to generic library, target intrinsic, target-specific, HLSL, HIP StdPar, or unsupported-builtin paths. It is part of Clang CodeGen’s bridge from AST `CallExpr` builtin invocations to LLVM IR.

Major visible responsibilities:

- Lower OpenCL `enqueue_kernel` overload shapes into runtime calls.
- Lower OpenCL kernel query builtins using enqueued block metadata.
- Lower half load/store builtins.
- Route device `printf` for NVPTX, AMDGCN, and AMD SPIR-V HIP targets.
- Emit LLVM intrinsics for canonicalize, thread pointer, XRay events, target builtins, AMX casts, and pointer masking.
- Lower Microsoft `va_list` builtins.
- Resolve CUDA device-side mangled names.
- Provide generic fallback behavior for builtin aliases, predefined libc functions, target builtins, HLSL builtins, and unsupported builtins.
- Implement `EmitBuiltinIsAligned` and `EmitBuiltinAlignTo`.

**Important Symbols and Configuration**

Key visible symbols:

- `CodeGenFunction::EmitBuiltinIsAligned`
- `CodeGenFunction::EmitBuiltinAlignTo`
- `BuiltinAlignArgs`
- `CreateArrayForSizeVar`
- `EmitRuntimeCall`
- `CGM.CreateRuntimeFunction`
- `CGM.getOpenCLRuntime().emitOpenCLEnqueuedBlock`
- `EmitTargetBuiltinExpr`
- `EmitHLSLBuiltinExpr`
- `EmitHipStdParUnsupportedBuiltin`
- `shouldEmitBuiltinAsIR`
- `emitLibraryCall`
- `checkTargetFeatures`

Important builtin cases include:

- OpenCL enqueue/query:
  - `BIget_kernel_work_group_size`
  - `BIget_kernel_preferred_work_group_size_multiple`
  - `BIget_kernel_max_sub_group_size_for_ndrange`
  - `BIget_kernel_sub_group_count_for_ndrange`
- Half builtins:
  - `BI__builtin_store_half`
  - `BI__builtin_store_halff`
  - `BI__builtin_load_half`
  - `BI__builtin_load_halff`
- Printf:
  - `BI__builtin_printf`
  - `BIprintf`
- Floating-point:
  - `BI__builtin_canonicalize*`
- Runtime/platform:
  - `BI__builtin_thread_pointer`
  - `BI__builtin_os_log_format`
  - `BI__xray_customevent`
  - `BI__xray_typedevent`
- Microsoft varargs:
  - `BI__builtin_ms_va_start`
  - `BI__builtin_ms_va_end`
  - `BI__builtin_ms_va_copy`
- CUDA:
  - `BI__builtin_get_device_side_mangled_name`

Configuration gates visible in the chunk:

- Target triple checks for `NVPTX`, `AMDGCN`, `SPIRV`, AMD vendor, and AMDHSA OS.
- `getLangOpts().HIP`
- `getLangOpts().HLSL`
- `getLangOpts().HIPStdPar`
- `getLangOpts().CUDAIsDevice`
- `getLangOpts().PointerOverflowDefined`
- `getCodeGenOpts().XRayInstrumentationBundle`
- `XRayInstrumentAttr`
- target TLS support via `TargetInfo::isTLSSupported`.

OpenCL runtime function names emitted here include:

- `__enqueue_kernel_varargs`
- `__enqueue_kernel_basic_events`
- `__enqueue_kernel_events_varargs`
- `__get_kernel_work_group_size_impl`
- `__get_kernel_preferred_work_group_size_multiple_impl`
- `__get_kernel_max_sub_group_size_for_ndrange_impl`
- `__get_kernel_sub_group_count_for_ndrange_impl`

**Dependencies**

This code depends heavily on Clang CodeGen infrastructure:

- AST entities: `CallExpr`, `Expr`, `QualType`, `DeclRefExpr`.
- CodeGen abstractions: `RValue`, `LValue`, `Address`, `ReturnValueSlot`, `CodeGenModule`, `CodeGenFunction`.
- LLVM IR building: `llvm::Value`, `llvm::Type`, `llvm::FunctionType`, `llvm::Function`, `llvm::Intrinsic`, `llvm::PointerType`, `llvm::IntegerType`, `llvm::ConstantInt`.
- Target/runtime services:
  - OpenCL runtime lowering.
  - CUDA runtime name lookup.
  - target triple and address-space mapping.
  - builtin metadata from `BuiltinInfo`.
  - LLVM data layout for pointer index width and preferred alignment.

**Risks and Edge Cases**

- OpenCL enqueue lowering relies on signature shape already being semantically validated. The code has asserts and an `llvm_unreachable`, but little defensive recovery.
- `CreateArrayForSizeVar` assumes at least one variadic size argument when used; otherwise `ElemPtr` would not be initialized. Visible call sites appear to use it only for vararg forms.
- Event pointer arguments handle null pointer constants specially because Sema allows literal `0`; non-null cases are cast into OpenCL generic address space.
- Runtime ABI compatibility is sensitive: argument order, integer widths, generic address-space pointer casts, and runtime function names must match the OpenCL runtime ABI.
- XRay event builtins silently produce ignored `RValue`s when instrumentation is disabled, the relevant bundle is absent, or attributes suppress emission.
- The target intrinsic path performs bitcasts/address-space casts to match LLVM intrinsic signatures. This is powerful but risky if builtin metadata and intrinsic signatures drift.
- AMX builtins need special vector/tile casts using `x86_cast_vector_to_tile` and `x86_cast_tile_to_vector`.
- `EmitBuiltinAlignTo` uses `ptrmask` for pointer alignment and integer `and` for integer alignment. It computes `alignment - 1` as a mask, so correctness depends on alignment values satisfying the builtin contract, likely power-of-two alignment.
- Pointer align-up behavior differs based on `PointerOverflowDefined`: either plain GEP or checked in-bounds GEP emission.

**Study Notes**

This chunk is a useful map of Clang’s builtin lowering strategy:

- First, explicitly handle builtins needing special ABI/runtime behavior.
- Then, lower builtin aliases and predefined libc functions through normal call machinery.
- Then, check target features and try LLVM target intrinsic mapping.
- Then, delegate to target-specific or language-specific builtin emitters.
- Finally, report unsupported builtin use and return undef.

The alignment helper is self-contained: `BuiltinAlignArgs` normalizes source, alignment, integer width, and mask; `EmitBuiltinIsAligned` tests low bits; `EmitBuiltinAlignTo` clears low bits after optional align-up adjustment.
