# Research: sources/llvm-project/clang/lib/Headers/avxvnniintrin.h

Source group: `group-004932-d22039b9d641`
Grouped report: `Docs/researches/groups/group-004932-d22039b9d641_research.md`

## `sources/llvm-project/clang/lib/Headers/avxvnniintrin.h`
- Purpose: exposes AVX-VNNI dot-product intrinsics as thin inline wrappers over Clang x86 builtins for 128-bit and 256-bit vectors.
- Important symbols/configuration: include guard requires transit through `<immintrin.h>`; `__DEFAULT_FN_ATTRS128/256` force `always_inline`, `nodebug`, `target("avxvnni")`, and minimum vector width; functions use `_avx_` names for MSVC compatibility.
- Dependencies/integration: relies on vector types like `__m128i`, `__m256i` and backend builtins such as `__builtin_ia32_vpdpbusd256`; comments note overlap with intrinsics already declared in `avx512vlvnniintrin.h`, so this header mainly provides alias coverage for the AVX-VNNI feature set.
- Risks/study notes: semantics differ between signed/unsigned multiplicands and between saturating vs non-saturating accumulations; wrappers do no validation, so codegen correctness depends entirely on builtin lowering and on compiling for AVX-VNNI-capable targets.
