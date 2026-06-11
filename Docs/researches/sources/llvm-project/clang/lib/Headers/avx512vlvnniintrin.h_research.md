# Research: sources/llvm-project/clang/lib/Headers/avx512vlvnniintrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlvnniintrin.h`
- Purpose: provides AVX-512 VNNI intrinsics for 128-bit and 256-bit vectors under `avx512vl,avx512vnni`, mainly dot-product accumulate instructions over byte and word lanes.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` set the VL+VNNI target attributes. Core unmasked intrinsics are macros like `_mm256_dpbusd_epi32`, `_mm_dpwssd_epi32`; masked and zero-masked variants are inline functions layered on top.
- Dependencies: uses Clang builtins `__builtin_ia32_vpdpbusd*`, `vpdpbusds*`, `vpdpwssd*`, `vpdpwssds*` and mask merges through `__builtin_ia32_selectd_128/256`; depends on vector type casts such as `__v32qu`, `__v16hi`, `__v8si`.
- Integration role: bridges Intel VNNI instruction names to Clang builtins and documents instruction semantics inline, which matters for frontend parsing and codegen tests that expect exact intrinsic spelling and mask behavior.
- Risks: the signed/unsigned mix is subtle: `dpbusd` consumes unsigned bytes from `A` and signed bytes from `B`, while `dpwssd` consumes signed 16-bit lanes on both sides. Saturating variants (`*ds`) differ semantically from plain accumulate forms and can be confused in review.
- Study notes: the documentation comments are unusually rich and effectively define the lane grouping rules. Masked wrappers compute the full operation first, then merge with `__S` or zero, matching common AVX-512 header conventions.
