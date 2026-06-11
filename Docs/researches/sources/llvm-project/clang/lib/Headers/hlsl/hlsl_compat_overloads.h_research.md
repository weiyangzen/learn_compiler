# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_compat_overloads.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_compat_overloads.h`
Purpose: adds deprecated compatibility overloads that emulate DXC-era permissive conversions for older HLSL modes.

Important symbols/configuration:
- Deprecation macros:
  - `_DXC_DEPRECATED_64BIT_FN`
  - `_DXC_DEPRECATED_INT_FN`
  - `_DXC_DEPRECATED_VEC_SCALAR_FN`
- Macro generators for unary/binary/ternary overload families across double, integer, and matrix inputs.
- Handwritten compatibility shims for:
  - `clamp`, `lerp`, `max`, `min` vector/scalar mixing
  - many math intrinsics (`acos`, `atan2`, `pow`, `sqrt`, etc.)

Dependencies/integration role:
- Depends on base typedefs (`float2`, `int64_t4`, `matrix<...>`) and `__detail::enable_if_t`.
- Included only for `__HLSL_VERSION <= __HLSL_202x`, so it is explicitly a legacy/transition layer.

Risks:
- Many overloads silently cast 64-bit or integer inputs to `float`, losing precision by design.
- The header intentionally preserves legacy lowering rather than type safety.
- `isinf` deprecation annotations use `_DXC_DEPRECATED_64BIT_FN(fn)` with `fn` literally undefined in that scope; that looks like a local typo and would produce a bad diagnostic string if accepted.
- Compatibility overload proliferation increases overload-resolution complexity and can mask intended modern API usage.

Study notes:
- Treat these as migration shims, not preferred APIs.
- The recurring pattern is “accept old type, cast to float/vector<float>/matrix<float>, forward to real intrinsic.”
