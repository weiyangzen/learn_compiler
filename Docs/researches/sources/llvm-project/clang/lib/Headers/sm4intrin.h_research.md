# Research: sources/llvm-project/clang/lib/Headers/sm4intrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sm4intrin.h`
Purpose: exposes x86 SM4 key-expansion and encryption round intrinsics for 128-bit and 256-bit vectors.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- Exports macro intrinsics `_mm_sm4key4_epi32`, `_mm256_sm4key4_epi32`, `_mm_sm4rnds4_epi32`, `_mm256_sm4rnds4_epi32`.
- Extensive pseudocode documents the SM4 S-box transform, linear transforms, and 4-round progression.

Dependencies:
- Builtins `__builtin_ia32_vsm4key4128/256` and `vsm4rnds4128/256`.

Integration role:
- Core x86 SM4 intrinsic API for 128-bit and 256-bit lanes; 512-bit form is split into `sm4evexintrin.h`.

Risks:
- All APIs are macros, not functions.
- State and round-key lane ordering is essential; the wrappers do nothing to protect against incorrectly packed inputs.
- Comment wording mixes “key expansion” and “encryption” families; callers need to choose the right one explicitly.

Study notes:
- The docs are the main semantic source: `key4` performs four key-schedule rounds, `rnds4` performs four cipher rounds.
- The 256-bit variants operate independently on 128-bit lanes rather than as one full 256-bit state.
