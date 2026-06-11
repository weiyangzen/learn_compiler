# Research: sources/llvm-project/clang/lib/CodeGen/CGHLSLRuntime.cpp

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGHLSLRuntime.cpp`
- Purpose: backend-agnostic HLSL runtime/codegen support. It handles HLSL buffer globals, resource binding initialization, entry-point materialization, semantic I/O, SPIR-V/DXIL metadata, special lvalue formation for buffers/resources, and buffer-layout-aware copies.
- Important symbols/configuration: `addDxilValVersion`, `addRootSignatureMD`, `emitBufferGlobalsAndMetadata`, `CGHLSLOffsetInfo::fromDecl`, `addBuffer`, `finishCodeGen`, `setHLSLEntryAttributes`, `emitEntryFunction`, `generateGlobalCtorDtorCalls`, `initializeBufferFromBinding`, `emitResourceArraySubscriptExpr`, `emitResourceArrayCopy`, `emitBufferArraySubscriptExpr`, `emitBufferMemberExpr`, `emitResourceMemberExpr`, and the internal `HLSLBufferCopyEmitter`.
- Dependencies/integration: uses AST HLSL attrs/resource types, `HLSLBufferLayoutBuilder`, `TargetCodeGenInfo`, LLVM HLSL root-signature metadata builders, DXIL/SPIR-V intrinsics, module flags, and convergence-token support. It is the main bridge between generic Clang codegen and target-specific HLSL ABI/resource conventions.
- Risks: many paths are intentionally incomplete and return `nullopt`/`llvm_unreachable` (`this`-based resource member access, whole resource-array member access, partial semantic coverage); SPIR-V semantic location assignment is stateful via `SPIRVLastAssigned*Location`; resource-array lowering assumes constant-size flattening and Sema-added binding attrs; global ctor/dtor support is implemented as a shader-entry rewrite hack rather than platform runtime support.
- Study notes: the core design patterns are (1) build metadata or wrapper entry functions around an existing lowered function, (2) reconstruct HLSL-visible resource objects locally from binding metadata, and (3) copy from padded cbuffer layout into ordinary in-memory layout element-by-element rather than raw memcpy.
