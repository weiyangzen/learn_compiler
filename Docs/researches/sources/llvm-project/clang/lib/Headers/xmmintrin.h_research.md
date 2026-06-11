# Research: sources/llvm-project/clang/lib/Headers/xmmintrin.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Headers/xmmintrin.h`
- Purpose: Clang’s SSE1 intrinsic header for x86/x86_64, defining `__m128`/`__m128_u` vector types, attribute macros, MXCSR control macros, and a large inline wrapper surface over LLVM/Clang x86 builtins.
- Important symbols/configuration: architecture gate (`__i386__`/`__x86_64__` only), hosted-only `mm_malloc.h`, `__DEFAULT_FN_ATTRS{,_SSE2}` target attributes, helper shuffles (`__trunc64`, `__zext128`, `__anyext128`, `__zeroupper64`), alignment macro `_MM_ALIGN16`, shuffle macro `_MM_SHUFFLE`, compare op constants `_CMP_*`, MXCSR masks `_MM_EXCEPT_*`, `_MM_MASK_*`, `_MM_ROUND_*`, `_MM_FLUSH_ZERO_*`.
- Visible API groups: scalar/vector float arithmetic (`_mm_add_*`, `_mm_sub_*`, `_mm_mul_*`, `_mm_div_*`, `_mm_sqrt_*`), approximate reciprocal/rsqrt, compare forms, integer conversions, loads/stores/alignment-sensitive moves, prefetch/streaming stores, shuffle/unpack/move helpers, MMX compatibility helpers, CSR getters/setters, transpose macro.
- Dependencies: `mmintrin.h`, optional `mm_malloc.h`, many `__builtin_ia32_*`, `__builtin_shufflevector`, `__builtin_elementwise_*`; tail-include of `emmintrin.h` when `__SSE2__` for backward compatibility.
- Integration role: this is the public ABI-facing bridge from portable intrinsic names to Clang codegen builtins; its attribute selection and exact type/layout definitions directly affect frontend compatibility with GCC/MSVC intrinsic expectations.
- Risks: heavy reliance on exact alignment and aliasing rules; many interfaces require immediate operands or CPU feature availability; NaN and exception semantics are encoded per intrinsic and easy to misuse; `_mm_maskmove_si64` contains page-boundary trap avoidance logic that is subtle but critical.
- Study notes: separate “pure vector expression” wrappers from true target builtins; note which routines are just utility constructors with no instruction mapping; the file mixes SSE1 names with SSE2-target helpers to emulate legacy MMX/SSE crossovers.
