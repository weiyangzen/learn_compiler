# Research: sources/llvm-project/clang/lib/Headers/sm3intrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sm3intrin.h`
Purpose: exposes x86 SM3 vector intrinsics for message schedule and rounds.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS128` uses `target("sm3")` and `__min_vector_width__(128)`.
- Exports `_mm_sm3msg1_epi32`, `_mm_sm3msg2_epi32`, and macro `_mm_sm3rnds2_epi32`.

Dependencies:
- Builtins `__builtin_ia32_vsm3msg1`, `vsm3msg2`, `vsm3rnds2`.

Integration role:
- High-level wrappers around the SM3 ISA instructions, with very detailed operation comments for packing and round evolution.

Risks:
- `_mm_sm3rnds2_epi32` is a macro and expects an immediate-like round selector semantics through `D`.
- State packing is nontrivial: comments explicitly rotate some input lanes before round processing.

Study notes:
- The pseudocode matters more than the wrapper bodies.
- `msg1` and `msg2` correspond to the two-stage SM3 schedule expansion; `rnds2` performs two rounds at a time.
