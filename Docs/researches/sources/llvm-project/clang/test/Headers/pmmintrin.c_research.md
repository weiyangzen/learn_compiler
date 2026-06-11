# Research: sources/llvm-project/clang/test/Headers/pmmintrin.c

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/pmmintrin.c`
Purpose: syntax-only smoke test that `<pmmintrin.h>` is usable when SSE3 is explicitly targeted. Important symbols/config: `foo` has `__target__("sse3")` and calls `_mm_mwait(0, 0)`; file is gated to x86 and marked `XFAIL` for Arm64EC Windows. Dependencies: `<pmmintrin.h>`. Integration role: ensures header declarations parse in both C and C++ freestanding modes. Risks/study: this checks availability only, not emitted instructions or runtime behavior.
