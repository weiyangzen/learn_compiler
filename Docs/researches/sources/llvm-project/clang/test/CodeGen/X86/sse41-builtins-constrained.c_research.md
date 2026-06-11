# Research: sources/llvm-project/clang/test/CodeGen/X86/sse41-builtins-constrained.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/sse41-builtins-constrained.c`
- Purpose: verifies constrained rounding lowering for SSE4.1 round intrinsics when rounding math is enabled.
- Key symbols/config: `_mm_round_pd/ps/sd/ss`, immediates `0b1000`, `0b1001`, `0b1010`, `0b1011`, `0b1100`, `0b0000`; run lines use `-frounding-math`.
- Dependencies/integration: uses `<immintrin.h>`; checks that no-exception forms lower to constrained generic ops like `roundeven`, `floor`, `ceil`, `trunc`, while MXCSR-driven forms remain x86-specific `llvm.x86.sse41.round.*`.
- Risks/study notes: key nuance is immediate decoding: some rounding modes are promoted to generic constrained IR, others must preserve MXCSR semantics. This file is a compact reference for that split.
