# Research: sources/llvm-project/clang/lib/Headers/avxifmaintrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avxifmaintrin.h`
- Purpose: defines AVX IFMA intrinsics for 128-bit and 256-bit VEX-encoded `VPMADD52HUQ` / `VPMADD52LUQ`, used for 52-bit limb multiply-add operations common in big-integer arithmetic.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avxifma` and become `constexpr` in C++11+. There is compatibility macro remapping under `#if !defined(__AVX512IFMA__) && defined(__AVXIFMA__)` so generic `_mm*_madd52*` names resolve to AVX forms when only AVX IFMA is enabled. The comment “must vex-encoding” signals encoding-sensitive intent.
- Dependencies: wrappers call `__builtin_ia32_vpmadd52huq128/256` and `vpmadd52luq128/256` over `__v2di` / `__v4di`. No masked variants exist in this file.
- Integration role: this header provides the non-AVX-512 IFMA intrinsic surface and also acts as a name-compatibility layer between AVX IFMA and AVX512 IFMA feature sets.
- Risks: semantics only consume the low 52 bits of each 64-bit lane in multiplicands, so callers using full 64-bit values without preconditioning may get surprising results. The macro aliasing section can also change which function name resolves based on feature defines, which matters for tests or conditional compilation.
- Study notes: unlike many AVX-512 headers, this file is documentation-heavy and return-value-only. The “hi” and “lo” variants differ only in whether they add bits `[103:52]` or `[51:0]` of the intermediate 104-bit product into `__X`.
