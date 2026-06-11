# Research: sources/llvm-project/clang/lib/Headers/hlsl/hlsl_basic_types.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_basic_types.h`
Purpose: defines the foundational scalar, vector, and matrix typedef surface for HLSL programs.

Important symbols/configuration:
- Scalar aliases:
  - 16-bit gated: `uint16_t`, `int16_t`, `float16_t`
  - always: `int32_t`, `uint`, `uint32_t`, `float32_t`, `uint64_t`, `int64_t`, `float64_t`
- Exhaustive vector typedef families (`bool1`..`bool4`, `float4`, `int64_t3`, etc.).
- Exhaustive matrix typedef families (`float4x4`, `uint3x2`, `double2x3`, etc.).
- 16-bit vector/matrix families are gated by `__HLSL_ENABLE_16_BIT`.

Dependencies/integration role:
- Relies on Clang HLSL builtin `vector<T, N>` and `matrix<T, R, C>` types already being understood by the frontend.
- Provides the canonical names used by all later intrinsic headers.

Risks:
- Type-width assumptions are embedded directly in typedefs; e.g. `uint64_t` is `unsigned long`, so correctness depends on the HLSL/Clang data model matching intended widths.
- This file is mostly mechanical duplication; omissions or mismatched aliases are easy to introduce and hard to spot.
- `half*` aliases are always declared, while some 16-bit support is separately gated, so frontend support must already define `half`.

Study notes:
- This file is the vocabulary layer, not behavior.
- The naming pattern is systematic: scalar name + vector length or `RxC` matrix shape.
