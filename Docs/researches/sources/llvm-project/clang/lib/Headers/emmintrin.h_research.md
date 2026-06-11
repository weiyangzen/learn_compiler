# Research: sources/llvm-project/clang/lib/Headers/emmintrin.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/emmintrin.h`
- Purpose: Clang’s SSE2 intrinsic header layer for x86/x86_64. It exposes `__m128d`/`__m128i` operations as inline C/C++ APIs mapped to vector ops and `__builtin_ia32_*` builtins.
- Important symbols/configuration: hard architecture guard (`__i386__` or `__x86_64__` only); includes `xmmintrin.h`; defines aligned and unaligned vector types (`__m128d`, `__m128d_u`, `__m128i_u`); function attributes force `target("sse2")`, `always_inline`, and minimum vector width 128. Some `_Float16`/`__bf16` vector typedefs are only exposed under `__SSE2__`.
- Implementation pattern: simple arithmetic/logical intrinsics often compile to vector expressions or element mutation (`__a[0] += __b[0]`), while instruction-specific behavior uses builtins like `__builtin_ia32_minsd`, `__builtin_ia32_cmpeqpd`, `__builtin_ia32_cvttpd2dq`. Shuffle/extract helpers rely heavily on `__builtin_shufflevector`.
- Dependencies/integration role: this header is part of Clang’s intrinsic ABI surface. It depends on compiler-recognized vector typedefs and builtins, not library code. It also exposes declarations for runtime instruction wrappers such as `_mm_clflush`, `_mm_lfence`, `_mm_mfence`, and `_mm_pause`.
- ABI/reliability details: aligned loads/stores (`_mm_load_pd`, `_mm_store_pd`, `_mm_load_si128`, `_mm_store_si128`) use raw pointer casts and require 16-byte alignment; unaligned variants use packed `__may_alias__` wrapper structs. Scalar FP intrinsics generally preserve upper lanes by mutating lane 0 and returning the original vector.
- Risks/study notes: immediate-based macros like `_mm_shuffle_epi32`, `_mm_extract_epi16`, `_mm_cmp_pd`, `_mm_slli_si128` depend on compile-time immediates; NaN semantics differ across compare families and are documented inline; some interfaces are x86_64-only (`_mm_cvtsi64_sd`, `_mm_cvtsd_si64`, `_mm_stream_si64`); denormals-zero helpers only manipulate CSR bits and assume `_mm_getcsr`/`_mm_setcsr` are available from included headers.
