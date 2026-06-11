# Research: sources/llvm-project/clang/lib/Headers/hexagon_types.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hexagon_types.h`
Purpose: target support header for Hexagon/QDSP6 scalar-vector/HVX programming. It defines 32-bit and 64-bit “vector” scalar containers, C/C++ accessors/builders, backward-compatible `Q6*` aliases, HVX packed vector types, and UDMA descriptor layouts.

Important symbols/configuration:
- Includes `hexagon_protos.h`; many higher-level helpers depend on target intrinsics declared there.
- Protects POSIX `B0` with `#pragma push_macro/pop_macro`.
- New API family: `HEXAGON_Vect64`, `HEXAGON_Vect32`, `HEXAGON_Vect64C`, `HEXAGON_Vect32C`, `HVX_Vect`, `HVX_Vector*`.
- Legacy compatibility family: `Q6Vect64`, `Q6Vect32`, `Q6Vect64C`, `Q6Vect32C`, `Q6VecPred*`.
- Target switches:
  - `__hexagon__`: use union-based update macros for `HEXAGON_*`.
  - `__qdsp6__`: same idea for legacy `Q6*`.
  - `__HVX__`, `__HVX_ARCH__`, `__HVX_LENGTH__`: enable HVX types and choose 64-byte vs 128-byte vector widths.
- UDMA constants and packed bitfield-ish descriptor structs:
  - `hexagon_udma_descriptor_type0_t`
  - `hexagon_udma_descriptor_type1_t`

Dependencies/integration role:
- Serves as the Clang-installed ABI-facing header for Hexagon codegen consumers.
- Bridges C macros, C++ wrappers, and target builtins so frontend code can express lane extraction/insertion without spelling builtins directly.
- HVX C++ wrapper default constructor depends on `Q6_W_vcombine_VV` and `Q6_V_vzero()` from the prototype header.

Risks:
- Union reinterpretation and fallback shift/mask paths encode byte/halfword ordering assumptions; portability is target/ABI dependent.
- Some fallback setters do not mask the highest inserted lane (`PUT_H3`, `PUT_B7`, `Q6` equivalents), so signed inputs rely on intended sign-extension semantics.
- Duplicated `HEXAGON_*` and `Q6*` APIs are near-clones, which raises drift risk.
- UDMA structs use C bitfields plus pointers; layout is compiler/ABI sensitive and should be treated as binary interface definitions, not portable wire formats.

Study notes:
- Read this as three layers: scalar-vector packing macros, C++ convenience wrappers, then HVX/UDMA target-specific ABI types.
- The “vector” 32/64-bit types are not SIMD vectors; they are integer containers with lane-oriented access macros.
- `HVX_VectorPair` splitting/combining is implemented with unions over true vector types, unlike the scalar pack/unpack helpers.
