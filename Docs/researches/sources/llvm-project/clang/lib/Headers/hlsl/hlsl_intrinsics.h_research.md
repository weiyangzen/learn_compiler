# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsics.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsics.h`
Purpose: primary inline implementation/declaration header for HLSL intrinsics.

Important symbols/configuration:
- Includes `hlsl_intrinsic_helpers.h`.
- Pulls generated inline/detail declarations from `hlsl_inline_intrinsics_gen.inc`.
- Handwritten intrinsics in the visible portion:
  - bit reinterpretation: `asfloat`, `asint`, `asuint`
  - 16-bit gated: `asint16`, `asuint16`
  - split-double `asuint(double, out uint, out uint)` builtin aliases
  - `firstbithigh`
  - `mul` cases 1,2,3,4,5,7

Dependencies/integration role:
- Works with `hlsl_alias_intrinsics.h` to cover the full overload matrix for `mul`.
- Depends heavily on `__detail` traits/helpers and on builtin alias macros defined earlier.

Risks:
- Overload partitioning is spread across generated content, this header, and `hlsl_alias_intrinsics.h`; missing one side can produce incomplete intrinsic coverage.
- `firstbithigh` returns `uint`/`vector<uint, N>` even for signed inputs, matching the helper contract but worth noting for callers.
- 16-bit variants are shader-model gated and disappear outside `__HLSL_ENABLE_16_BIT`, so code using them is configuration-sensitive.

Study notes:
- The visible pattern is: reinterpretation intrinsics use `bit_cast`, arithmetic/simple structural intrinsics are inline, backend-sensitive matrix forms are aliased elsewhere.
- The split-double `asuint` overloads are pure declarations tied directly to a builtin, not header implementations.
