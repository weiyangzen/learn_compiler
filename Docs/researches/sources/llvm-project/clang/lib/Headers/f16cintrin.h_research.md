# Research: sources/llvm-project/clang/lib/Headers/f16cintrin.h

Source group: `group-004933-ee0294a61c73`
Grouped report: `Docs/researches/groups/group-004933-ee0294a61c73_research.md`

## `sources/llvm-project/clang/lib/Headers/f16cintrin.h`
- Purpose: exposes F16C half-precision conversion intrinsics for scalar, 128-bit, and 256-bit forms.
- Important symbols/configuration: requires inclusion through `immintrin.h`; defines `__DEFAULT_FN_ATTRS128/256` with `target("f16c")` and min vector width 128/256; C++11+ versions are `constexpr`.
- Implementation pattern: float-to-half conversions are macro wrappers around `__builtin_ia32_vcvtps2ph` / `__builtin_ia32_vcvtps2ph256`; half-to-float uses `__builtin_bit_cast(__fp16, ...)` for scalar and `__builtin_convertvector` for vector forms.
- Dependencies/integration role: relies on Clang builtin support for `__fp16`, vector shuffles, and F16C codegen. The note explicitly says Clang keeps the 128-bit forms here instead of `emmintrin.h` because it does not emulate them with a library call.
- Risks: rounding-control operands are macro immediates, so callers must treat `imm` as instruction-encoding data; `_mm_cvtph_ps` only consumes the lower 64 bits of the input `__m128i`; `_mm256_cvtph_ps` consumes all 8 packed halves from a 128-bit input.
- Study notes: this header mixes true instruction builtins with language-level conversions, so some semantics come from Clang’s type system rather than a one-to-one builtin wrapper.
