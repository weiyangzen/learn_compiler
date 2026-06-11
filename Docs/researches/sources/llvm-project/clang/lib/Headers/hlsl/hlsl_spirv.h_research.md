# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_spirv.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_spirv.h`
Purpose: minimal SPIR-V-specific type helpers exposed under `hlsl::vk`.

Important symbols/configuration:
- `integral_constant<T, v>`
- marker `Literal<T>`
- type aliases:
  - `SpirvType<Opcode, Size, Alignment, Operands...>`
  - `SpirvOpaqueType<Opcode, Operands...>`
- Both aliases wrap frontend builtin `__hlsl_spirv_type<...>`.

Dependencies/integration role:
- Included only when `__spirv__` is defined from the umbrella header.
- Provides a typed surface for SPIR-V entities without exposing the raw builtin spellings directly.

Risks:
- This file is thin by design; any semantic guarantees come from the compiler builtin, not from header logic.
- Template parameters like `Opcode`, `Size`, and `Alignment` are ABI/codegen-relevant and unchecked here.

Study notes:
- The namespace split `hlsl::vk` signals that this is target-specific augmentation, not generic HLSL syntax support.
- `SpirvOpaqueType` is just the zero-size/zero-alignment specialization pattern.
