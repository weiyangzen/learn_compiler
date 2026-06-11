# Research: sources/llvm-project/clang/lib/Headers/gfniintrin.h

Source group: `group-004934-06ed5d22c644`
Grouped report: `Docs/researches/groups/group-004934-06ed5d22c644_research.md`

## `sources/llvm-project/clang/lib/Headers/gfniintrin.h`
- **Purpose:** x86 GFNI wrapper header exposing Intel-style intrinsics for GF(2^8) affine transforms and byte-wise multiply. It is intentionally not standalone: it errors unless included through `<immintrin.h>`.
- **Important symbols/configuration:** `__DEFAULT_FN_ATTRS*` macros encode feature gating and vector width for each form:
  - `__DEFAULT_FN_ATTRS`: `gfni`, 128-bit
  - `__DEFAULT_FN_ATTRS_Y`: `avx,gfni`, 256-bit
  - `__DEFAULT_FN_ATTRS_VL128` / `VL256`: `avx512bw,avx512vl,gfni`
  - `__DEFAULT_FN_ATTRS_Z`: `avx512f,gfni`, 512-bit
  - `__DEFAULT_FN_ATTRS_Z_MASK`: `avx512bw,gfni`, 512-bit masked
  In C++11+ these wrappers are also `constexpr`.
- **API surface:** defines `_mm_*`, `_mm256_*`, and `_mm512_*` families for `gf2p8affineinv`, `gf2p8affine`, and `gf2p8mul`, plus AVX-512 mask and maskz variants. The affine forms are macros; the multiply forms are `static __inline__` functions.
- **Dependencies:** relies on vector types such as `__m128i`, `__m256i`, `__m512i`, mask types, zero constructors, and Clang x86 builtins like `__builtin_ia32_vgf2p8affineqb_*`, `__builtin_ia32_vgf2p8mulb_*`, and `__builtin_ia32_selectb_*`. Availability is additionally gated by `__AVXINTRIN_H`, `__AVX512BWINTRIN_H`, and `__AVX512VLBWINTRIN_H`.
- **Integration role:** this is a frontend compatibility layer translating public intrinsic names into target-specific builtins with the exact codegen features attached, so users can call GFNI operations without manually writing target attributes or builtin names.
- **Risks:** immediate operand `I` is forcibly cast to `char`, so out-of-range constants truncate silently. The macro-based wrappers can be less debugger-friendly than the inline functions. There is also a visible cleanup asymmetry: `__DEFAULT_FN_ATTRS_Z_MASK` is defined but not `#undef`’d at the end, unlike the other attribute macros.
- **Study notes:** the naming pattern is very regular: base operation, vector width prefix, then optional `mask`/`maskz`. The masked forms are implemented as “compute full result, then select with builtin mask merge,” which is useful when tracing lowering.
