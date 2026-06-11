# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVBase.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSPIRVBase.td`
This is the shared base layer for SPIR-V builtins.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- `class SPIRVBuiltin<string prototype, list<Attribute> Attr> : Builtin`
  - Spelling prefix: `__builtin_spirv_`
  - Always prepends `NoThrow` by concatenating `[NoThrow]` with the provided attribute list.

Dependencies/integration role:
- Common foundation reused by the SPIR-V CL, common, and Vulkan-specific builtin files.
- Centralizes spelling policy and default attribute behavior.

Risks:
- `NoThrow` is injected unconditionally, so child files repeating `NoThrow` in their explicit attribute lists create redundant metadata.
- This is `Builtin`, not `TargetBuiltin`; target gating is not modeled at this layer.

Study notes:
- Very small, but important because all later SPIR-V builtin declarations inherit its spelling and attribute policy.
- The fact that attributes are list-concatenated is the key implementation detail.
