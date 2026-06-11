# Research: sources/llvm-project/clang/lib/Headers/pmmintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/pmmintrin.h`
Purpose: native x86 SSE3 header exposing standard intrinsics via Clang builtins and vector shuffles. Important symbols include `__DEFAULT_FN_ATTRS[_CONSTEXPR]` targeting `"sse3"` and functions like `_mm_lddqu_si128`, `_mm_addsub_ps/pd`, `_mm_hadd_*`, `_mm_hsub_*`, `_mm_movehdup_ps`, `_mm_moveldup_ps`, `_mm_monitor`, and `_mm_mwait`; `_mm_loaddup_pd` is just `_mm_load1_pd`. Dependencies are `<emmintrin.h>` types and builtins such as `__builtin_ia32_haddps`, `__builtin_shufflevector`, `__builtin_ia32_monitor`. Integration role is as the canonical compiler header for SSE3 codegen. Risk/study note: monitor/mwait are exposed directly and may not be usable outside privileged/allowed environments.
