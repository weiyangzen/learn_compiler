# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_alias_intrinsics.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_alias_intrinsics.h`
Purpose: declares HLSL intrinsic overloads that are best lowered as frontend builtins rather than expressed as header-only code.

Important symbols/configuration:
- Attribute macros:
  - `_HLSL_BUILTIN_ALIAS(builtin)` -> `clang_builtin_alias`
  - `_HLSL_AVAILABILITY(...)`
  - `_HLSL_AVAILABILITY_STAGE(...)`
  - 16-bit gated variants `_HLSL_16BIT_AVAILABILITY*`
- Generated declarations are pulled from `hlsl_alias_intrinsics_gen.inc`.
- Handwritten builtin aliases:
  - `mul` for vector-matrix, matrix-vector, matrix-matrix
  - `transpose`
  - `select` for scalar and vector conditions

Dependencies/integration role:
- Depends on `vector`, `matrix`, and `__detail::enable_if_t` / `is_arithmetic` from earlier headers.
- Complements `hlsl_intrinsics.h`: elementwise/scalar cases stay inline there, matrix-lowering cases land here so Clang can lower to matrix intrinsics.

Risks:
- Availability behavior changes when `__HLSL_ENABLE_16_BIT` is absent: 16-bit overload declarations may disappear or degrade to empty attribute expansions.
- The overload set is intentionally selective; callers may see surprising resolution differences versus DXC if types do not exactly match supported forms.

Study notes:
- The key design is “declare, don’t implement” for operations that need target-aware lowering.
- `select` is broader than plain ternary syntax because it covers vector-bool conditions and scalar splats.
