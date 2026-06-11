# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_14.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_14.cpp`
Purpose: regression test for implicit `#pragma omp target` mapping when the mapped object is a templated class instance (`SSST<x>`) and the target region appears in both a normal member and a member template.

Important symbols/configuration: `SSST<x>` with fields `a` and `b`; methods `foo` and `bar<y>`; `implicit_maps_templated_class`. `CK15` gates the checks. FileCheck constants `[[SIZES]]`/`[[TYPES]]` assert exact map-size and map-type arrays, including member-of and private-value encodings. Separate `CK15-64`/`CK15-32` checks cover pointer-width-sensitive IR and the `SIMD-ONLY14` path asserts no `__kmpc`/`__tgt` calls under `-fopenmp-simd`.

Dependencies/integration role: depends on `clang_cc1` OpenMP offloading codegen, `__tgt_target_kernel` lowering, PCH replay, and target triples for `powerpc64le` and `i386`. It exercises how class `this`, member addresses, and scalar arguments are packaged into target kernel arguments.

Risks/study notes: brittle against IR layout or map-flag renumbering changes; the explicit numeric map-type constants are high-signal but expensive to maintain. Study the distinction between the outer object mapping and per-member derived entries, plus the 32-bit vs 64-bit argument load/store differences.
