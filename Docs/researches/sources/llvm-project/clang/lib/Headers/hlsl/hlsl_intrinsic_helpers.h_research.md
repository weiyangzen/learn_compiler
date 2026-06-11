# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsic_helpers.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsic_helpers.h`
Purpose: shared inline helper implementations for HLSL intrinsics that need fallback logic or target-specific branching.

Important symbols/configuration:
- Numeric helpers:
  - `length_impl`
  - `dot2add_impl`
  - `mul_vec_impl`
  - `reflect_impl`
  - `refract_impl`
  - `fmod_impl`, `fmod_vec_impl`
  - `smoothstep_impl`
  - `lit_impl`
  - `faceforward_impl`
  - `firstbithigh_impl`
  - `ddx_impl`, `ddy_impl`, `fwidth_impl`
- Uses `__has_builtin(...)` to prefer SPIR-V or DX builtins when available.
- `__DIRECTX__` switches change `fmod` semantics and `firstbithigh` post-processing.

Dependencies/integration role:
- Included by `hlsl_intrinsics.h`; these are the implementation substrate for many inline intrinsics and generated declarations.
- Bridges frontend builtins with portable header fallbacks.

Risks:
- Several helpers assume other intrinsics already exist (`dot`, `sqrt`, `mad`, `select`, `frac`, `abs`, `or`, `saturate`), so include order and generated declarations are critical.
- `firstbithigh_impl` compensates for a documented DirectX bit-order mismatch; that is a subtle correctness hotspot.
- `refract_impl` computes `sqrt(K)` before masking negative `K` with `select`, so behavior depends on backend treatment of invalid sqrt inputs.
- Double-vector `mul_vec_impl` manually unrolls with `[unroll]`, making correctness/performance partially backend-dependent.

Study notes:
- This file is where semantic differences between SPIR-V and DirectX are normalized.
- Helpers are mostly “policy” code: pick builtin if available, otherwise spell the math in HLSL.
