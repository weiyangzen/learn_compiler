# Research: sources/llvm-project/clang/lib/CodeGen/CGHLSLRuntime.h

Source group: `group-004880-59cf1c611a53`
Grouped report: `Docs/researches/groups/group-004880-59cf1c611a53_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGHLSLRuntime.h`
- Purpose: declares the `CGHLSLRuntime` abstraction and the HLSL-specific codegen hooks consumed by `CodeGenModule`/`CodeGenFunction`.
- Important symbols/configuration: `GENERATE_HLSL_INTRINSIC_FUNCTION` macro auto-maps many runtime operations to either `llvm::Intrinsic::dx_*` or `llvm::Intrinsic::spv_*`; `CGHLSLOffsetInfo` models explicit/implicit cbuffer offsets; `CGHLSLRuntime` exposes buffer/root-signature emission, entry-function synthesis, semantic load/store helpers, resource/buffer lvalue hooks, and buffer-copy helpers.
- Dependencies/integration: includes Clang HLSL attrs/types plus LLVM DirectX/SPIR-V intrinsic headers; `LayoutTypes` caches synthesized layout structs and `SPIRVLastAssignedInputSemanticLocation` / `SPIRVLastAssignedOutputSemanticLocation` preserve location assignment state.
- Risks: intrinsic getter macro only supports `dxil` and `spirv` and crashes for other arches; many public methods return optional results, so callers must correctly fall back to generic codegen when HLSL-special handling does not apply.
- Study notes: this header is the quickest inventory of what HLSL lowering exists in this subset: semantics, resource handles, buffer layout, entry wrapping, and target-selected intrinsic families.
