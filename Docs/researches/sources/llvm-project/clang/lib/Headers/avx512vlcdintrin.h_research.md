# Research: sources/llvm-project/clang/lib/Headers/avx512vlcdintrin.h

Source group: `group-004928-14be62b7545c`
Grouped report: `Docs/researches/groups/group-004928-14be62b7545c_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlcdintrin.h`

- Purpose: compact AVX-512VL+AVX-512CD header exposing conflict-detection, leading-zero-count, and mask-broadcast intrinsics for 128-bit and 256-bit vectors.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128` / `__DEFAULT_FN_ATTRS256` target `avx512vl,avx512cd`; in C++11+ the attribute macros themselves include `constexpr`. Inclusion is gated behind `immintrin.h`.
- Core API surface: `_mm*_broadcastmb_epi64` and `_mm*_broadcastmw_epi32` replicate mask values into all lanes; `_mm*_conflict_epi32/epi64` wrap `vpconflict` builtins with masked passthrough and zeroing variants; `_mm*_lzcnt_epi32/epi64` compute per-lane leading-zero counts with masked variants.
- Dependencies visible here: uses generic constructors like `_mm_set1_epi32`, `_mm256_set1_epi64x`, zero constructors, and Clang builtins `__builtin_ia32_vpconflictsi*`, `__builtin_ia32_vpconflictdi*`, `__builtin_ia32_selectd/selectq_*`, plus `__builtin_elementwise_clzg`.
- Integration role: provides the narrow-width AVX-512CD layer that maps Intel intrinsic names directly onto LLVM/Clang builtins. It is straightforward ABI-wise because everything is `static __inline__` and no out-of-line symbols are introduced.
- Risks and subtleties: broadcast helpers broadcast the numeric mask value as a scalar, not a lane-wise expanded boolean mask; `lzcnt` semantics for zero lanes are explicitly defined through the second `clzg` operand (`32` or `64`), so this file depends on Clang builtin behavior rather than a target-specific lzcnt builtin; 256-bit conflict functions still use `__mmask8` because their outputs are 4x64 or 8x32 lanes.
- Study notes: this header is a good minimal example of Clang’s intrinsic style: direct builtin for ISA-specific ops, `select*` builtins for masked forms, and occasional reuse of generic elementwise builtins when a dedicated x86 builtin is unnecessary.
