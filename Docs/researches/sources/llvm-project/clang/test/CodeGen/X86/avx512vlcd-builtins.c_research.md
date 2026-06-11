# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlcd-builtins.c

Source group: `group-005731-decad369b076`
Grouped report: `Docs/researches/groups/group-005731-decad369b076_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlcd-builtins.c`
- Purpose: verifies AVX512VL+AVX512CD builtin lowering for mask broadcast, conflict-detection, and leading-zero-count intrinsics, including masked and mask-zeroing variants.
- Configuration: C/C++ on Darwin x86 targets with `-flax-vector-conversions=none`, plus reruns under the experimental constant interpreter; `UNSUPPORTED: target=arm{{.*}}` documents a known SIGBUS issue from LLVM issue `172994`.
- Important symbols: `_mm[_256]_broadcastm{b,w}_epi{64,32}`, `_mm[_256]_conflict_epi{32,64}`, `_mm[_256]_lzcnt_epi{32,64}`, corresponding `_mask`/`_maskz` variants, and IR checks for `@llvm.x86.avx512.conflict.{d,q}.{128,256}`, `@llvm.ctlz.*`, `icmp`, `shufflevector`, `zext`, and `select`.
- Dependencies: `immintrin.h` for intrinsics and `builtin_test_helpers.h` for `TEST_CONSTEXPR` plus `match_v*` helpers.
- Integration role: ensures Clang lowers higher-level AVX512CD intrinsics either to dedicated LLVM intrinsics or to canonical IR sequences, especially where semantics are not a single target intrinsic.
- Risks/study notes: `lzcnt` zero handling is a key semantic point, so the test checks post-`ctlz` zero fixups explicitly; mask broadcast paths rely on bit packing/unpacking details; conflict tests use carefully chosen duplicate patterns to expose prefix-conflict behavior.
