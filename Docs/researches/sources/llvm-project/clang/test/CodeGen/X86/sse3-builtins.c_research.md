# Research: sources/llvm-project/clang/test/CodeGen/X86/sse3-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse3-builtins.c`
- Purpose: SSE3 intrinsic coverage for horizontal ops, addsub ops, duplicate-move helpers, and unaligned load-dqu behavior.
- Key symbols/config: `_mm_addsub_pd/ps`, `_mm_hadd_pd/ps`, `_mm_hsub_pd/ps`, `_mm_lddqu_si128`, `_mm_loaddup_pd`, `_mm_movedup_pd`, `_mm_movehdup_ps`, `_mm_moveldup_ps`, plus `TEST_CONSTEXPR`.
- Dependencies/integration: uses `<immintrin.h>` and helper matchers; checks `llvm.x86.sse3.*` intrinsics and pure `shufflevector` duplication patterns.
- Risks/study notes: good for studying mixed lowering styles within one ISA extension: some ops map to target intrinsics, others collapse to generic vector shuffles.
