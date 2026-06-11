# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/pmmintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/pmmintrin.h`
Purpose: PowerPC implementation of SSE3 intrinsics on top of the PPC SSE2 wrapper. Important APIs are `_mm_addsub_*`, `_mm_hadd_*`, `_mm_hsub_*`, `_mm_movehdup_ps`, `_mm_moveldup_ps`, `_mm_loaddup_pd`, `_mm_movedup_pd`, and `_mm_lddqu_si128`, implemented with `vec_perm`, `vec_merge*`, `vec_xor`, and VSX loads; comments explicitly state `_mm_monitor`/`_mm_mwait` have no PowerISA equivalent and are omitted. Integration role is a thin translation layer between x86 SSE3 source and PPC vector operations. Risk/study note: horizontal ops require reshuffling and can have different cost/latency characteristics than native x86.
