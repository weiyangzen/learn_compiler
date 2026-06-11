# Research: sources/llvm-project/clang/lib/Headers/avx512ifmavlintrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512ifmavlintrin.h`
- Purpose: AVX-512 IFMA wrappers for VL forms, exposing 128-bit and 256-bit variants of the same 52-bit-limb arithmetic.
- Important symbols/config: `__DEFAULT_FN_ATTRS128/256` target `avx512ifma,avx512vl`; defines `_mm{,256}_madd52{hi,lo}_epu64` and masked forms.
- Dependencies: uses `__builtin_ia32_vpmadd52h/luq128/256` and `__builtin_ia32_selectq_128/256`; conditional macros are emitted when `__AVXIFMA__`/`__AVX512IFMA__` are absent, while inline overloads appear when `__AVX512IFMA__` is defined.
- Integration role: extends IFMA coverage to narrower vectors so frontend code can share intrinsic names across VL-enabled targets.
- Risks: dual macro/function definitions are configuration-sensitive; code review should watch which path is active under different feature macros; masks are still lane-count based (`__mmask8` for both 128 and 256).
- Study notes: compare this with `avx512ifmaintrin.h` to see the standard LLVM header pattern: full-width header plus a VL companion with identical semantics and narrower builtin entry points.
