# Research: sources/llvm-project/clang/include/clang/AST/HLSLResource.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/HLSLResource.h`
- Purpose: shared HLSL helper utilities for reasoning about resource bindings, dimensions, counter handles, and generated names for embedded resources.
- Important symbols: `hlsl::ResourceBindingAttrs` unifies DX-style register binding and SPIR-V Vulkan binding attrs; `getResourceDimensions()` maps DXIL resource dimensions to scalar dimension counts; `hasCounterHandle()` inspects record layout conventions for counter resources; `EmbeddedResourceNameBuilder` incrementally constructs stable synthetic names.
- Dependencies/configuration: depends on `ASTContext`, HLSL-specific attrs, `TargetInfo` triple checks, and LLVM HLSL/DXIL resource enums. SPIR-V behavior is conditional on target triple.
- Integration role: bridges Sema and CodeGen for resource metadata, especially when resources are embedded within structs/classes and need globally stable synthesized names or implicit binding ordering.
- Risks: `ResourceBindingAttrs` mixes explicit and implicit binding state, including mutable assignment of implicit order IDs through attrs; callers must respect assertions around explicitness and counter IDs. `hasCounterHandle()` hard-codes a layout convention that the second field is the counter resource handle.
- Study notes: `EmbeddedResourceNameBuilder` is likely ABI-relevant for matching declarations and uses across phases, so delimiter choices (`::`, `.`, array indices) matter beyond just diagnostics.
