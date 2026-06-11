# Research: sources/llvm-project/clang/lib/Headers/avx512vlvbmi2intrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlvbmi2intrin.h`
- Purpose: exposes AVX-512 VBMI2 intrinsics for 128-bit and 256-bit vectors under `avx512vl,avx512vbmi2`, covering compress/expand, masked load/store variants, fixed-count funnel shifts (`shldi`/`shrdi`), and variable-count funnel shifts (`shldv`/`shrdv`).
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` attach `__target__`, `__always_inline__`, `__nodebug__`, and minimum vector width; C++11 builds add `constexpr` wrappers. The file is gated behind `__IMMINTRIN_H`, so it is intended as an internal leaf included via `<immintrin.h>`.
- Dependencies: relies heavily on Clang x86 builtins such as `__builtin_ia32_compress*`, `expand*`, `expandload*`, `compressstore*`, `vpshld*`, `vpshrd*`, `select*`, and `__builtin_elementwise_fshl`/`fshr`; also depends on vector typedefs like `__v8hi`, `__v32qi`, and zero constructors like `_mm_setzero_si128`.
- Integration role: this is a compiler-header ABI shim, mapping Intel intrinsic names to exact builtin calls and mask-selection patterns so user code can target VBMI2 instructions without handwritten builtins.
- Risks: immediate-count forms are macros, so arguments may be evaluated in macro context and the shift count is only cast to `int`, not range-validated here; masked forms rely on correct mask widths (`__mmask8`, `__mmask16`, `__mmask32`); `_mm*_shrdv_*` explicitly swaps `__A` and `__B` for `fshr`, which is easy to misread if comparing against `shldv`.
- Study notes: the file shows two implementation styles: direct builtin wrappers for stateful operations like compress/expand, and macro aliases plus `select*` masking for immediate shift forms. The `mask` variants preserve `S`/`A`, while `maskz` variants merge with zero vectors.
