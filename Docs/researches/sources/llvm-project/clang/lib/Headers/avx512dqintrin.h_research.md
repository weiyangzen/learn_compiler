# Research: sources/llvm-project/clang/lib/Headers/avx512dqintrin.h

Source group: `group-004926-4565ab85011a`
Grouped report: `Docs/researches/groups/group-004926-4565ab85011a_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512dqintrin.h`
- Purpose: AVX-512DQ intrinsic header for doubleword/quadword mask ops, 64-bit integer arithmetic, bitwise ops on `ps/pd`, wide conversion/range/reduce/fpclass intrinsics, broadcasts, extracts/inserts, and movemask conversions.
- Important configuration: guarded by `__IMMINTRIN_H`; defines `__DEFAULT_FN_ATTRS512` and `__DEFAULT_FN_ATTRS` with `__target__("avx512dq")`; adds C++11+ `constexpr` variants via `__DEFAULT_FN_ATTRS*_CONSTEXPR`.
- Important symbols: 8/16-bit mask register ops (`_knot_mask8`, `_kand*`, `_ktest*`, `_kadd*`, shifts, convert/load/store); `_mm512_mullo_epi64`; bitwise `xor/or/and/andnot` for `__m512` and `__m512d`; large families of floating/integer conversion intrinsics with masked and rounded forms; `range*` and `reduce*` macros for scalar/vector FP transforms; movemask and mask-to-vector conversions; subvector broadcast/extract/insert helpers; FP-classification mask intrinsics.
- Dependencies visible in-file: heavy use of `__builtin_ia32_*` conversion/selection/range/reduce/fpclass builtins, generic `__builtin_convertvector`, `__builtin_shufflevector`, and external helpers/constants such as `_MM_FROUND_CUR_DIRECTION`, `_mm512_setzero_*`, `_mm256_setzero_*`, `_mm_setzero_*`, and base vector/mask typedefs.
- Integration role: this header is a major frontend mapping layer for AVX-512DQ instructions whose semantics need explicit rounding controls, lane extraction/insertion, and mask plumbing. Macro APIs are used where immediates or rounding-control constants must stay as compile-time arguments.
- Risks: many APIs are macro-based and accept immediate operands or rounding constants without strong validation; conversion families are easy to misuse because signed/unsigned and rounded/truncating variants differ only slightly in name; emitted behavior depends on `_MM_FROUND_*` constants and builtin lowering rather than visible C logic; users must already have the broader AVX-512 type ecosystem in scope.
- Study notes: this file is useful for understanding how Clang models complex ISA features. Simple ops use vector syntax, mid-complexity ops use direct builtins, and instruction families with immediates/rounding are exposed as macros to preserve constant-expression requirements and match Intel intrinsic naming.
