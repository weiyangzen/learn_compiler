# Research: sources/llvm-project/clang/lib/Headers/ppc_wrappers/tmmintrin.h

Source group: `group-004939-8b3a48c01af8`
Grouped report: `Docs/researches/groups/group-004939-8b3a48c01af8_research.md`

## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/tmmintrin.h`
Purpose: PowerPC implementation of SSSE3 intrinsics. Key APIs include absolute value, `alignr`, horizontal add/subtract variants, byte shuffles, sign operations, `_mm_maddubs_*`, and `_mm_mulhrs_*`, all built from AltiVec permutation, merge, saturating arithmetic, and multiply operations with endian-sensitive paths. Integration role is to bridge another x86 SIMD generation in the PPC wrapper hierarchy, included from `smmintrin.h`. Risks/study notes: `alignr` has distinct constant/non-constant paths and explicit large-count handling, so it is a good file to study for how the wrappers emulate x86 byte-lane concatenation semantics on PPC.
