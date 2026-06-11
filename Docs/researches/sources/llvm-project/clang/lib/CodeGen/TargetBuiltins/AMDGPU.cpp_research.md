# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/AMDGPU.cpp

Source group: `group-004893-6a2de655c162`
Grouped report: `Docs/researches/groups/group-004893-6a2de655c162_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/AMDGPU.cpp`
Purpose: lowers AMDGPU and related builtins to LLVM IR intrinsics, atomic/fence instructions, metadata, and ABI-version-dependent runtime queries for Clang CodeGen.

Important symbols/configuration:
- `CodeGenFunction::EmitAMDGPUBuiltinExpr` is the main dispatcher. It maps many `clang::AMDGPU::BI__builtin_*` IDs to intrinsic calls, custom marshaling, metadata attachment, or explicit IR construction.
- Helper families:
  - FP helpers: `emitBinaryExpMaybeConstrainedFPBuiltin`, `emitFPIntBuiltin`.
  - ABI/runtime queries: `EmitAMDGPUDispatchPtr`, `EmitAMDGPUImplicitArgPtr`, `EmitAMDGPUWorkGroupSize`, `EmitAMDGPUGridSize`, plus `emitAMDGPUWorkGroupSizeV4/V5`.
  - Texture/image helpers: `loadTextureDescPtorAsVec8I32`, `emitAMDGCNImageOverloadedReturnType`.
  - Atomic/scope helpers: `mapCABIAtomicOrdering`, `getAMDGPUSyncScopeStr`, `emitScopeMD`, `ProcessOrderScopeAMDGCN`, `AddAMDGPUFenceAddressSpaceMMRA`.
  - SPIR-V predicate helpers: `mapScopeToSPIRV`, `GetAMDGPUPredicate`.
- Code Object ABI handling is explicit: `EmitAMDGPUWorkGroupSize` selects COV_4 vs COV_5+ layout, or emits an ABI-version global lookup when compiling ABI-agnostic libraries.
- The file also attaches optimization/codegen metadata such as `MD_range`, `MD_invariant_load`, `MD_noundef`, `MD_mmra`, `amdgpu.no.fine.grained.memory`, and `amdgpu.ignore.denormal.mode`.

Dependencies:
- Heavily depends on Clang CodeGen (`CGBuiltin.h`, `CodeGenFunction`, `CodeGenModule`), target info/options, builtin ID tables, sync scope mapping, and LLVM intrinsic namespaces for AMDGPU, R600, and SPIR-V.
- Uses LLVM IR building APIs, atomic orderings, sync scopes, metadata builders, and address-space constants (`llvm::AMDGPUAS::*`).

Integration role:
- This is the backend-facing builtin lowering layer for AMDGPU targets in Clang: frontend builtin calls are translated here into the exact LLVM IR shape expected by AMDGPU backends and optimizers.
- It also bridges source-level ABI and platform differences, such as HSA packet vs implicit-kernarg layout, string-vs-enum memory scopes, SPIR-V-specific scope names, and builtin signatures that do not match intrinsic signatures directly.
- Large builtin families (image ops, WMMA/SWMMA, matrix ops, buffer ops, atomics) are normalized here before the LLVM AMDGPU backend sees them.

Risks:
- The dispatcher is very large and manually enumerated; missing a builtin case or mismatching overload typing can silently miscompile or fall back to `nullptr`.
- Several paths assume constant arguments (`cast<ConstantInt>`, string literals for scopes/address spaces). Invalid frontend acceptance would crash or emit errors late.
- ABI-version-sensitive workgroup-size code depends on fixed struct offsets; those are brittle if runtime packet layouts evolve.
- WMMA/SWMMA lowering is especially error-prone: argument reordering, dropped negation modifiers, optional clamp/default arguments, return-type-driven intrinsic overloading, and gfx-version-specific behavior are all encoded manually.
- Some comments note intentional compromises or pending work, e.g. fat pointers not plumbed through Clang, native atomic emission depending on metadata, and `FIXME-GFX10` handling for compare masks.

Study notes:
- The best way to understand this file is by grouping cases: wave ops, FP math, atomics/fences, memory/buffer ops, image ops, matrix ops, and ABI/runtime queries.
- `EmitAMDGPUWorkGroupSize` is a compact example of the style: target-option inspection, ABI fallback logic, IR loads with metadata, and target intrinsic queries.
- The atomic/fence helpers are a key integration point: they show how Clang translates C/C++ memory model inputs into LLVM ordering, sync scopes, and AMDGPU-specific metadata requirements.
- The image and WMMA sections are notable because builtin signatures often do not match intrinsic signatures; the file explicitly repacks vectors, extracts/extends struct returns, and computes overload type lists.
