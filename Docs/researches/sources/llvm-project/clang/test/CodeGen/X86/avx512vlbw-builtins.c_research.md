# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlbw-builtins.c

Source group: `group-005730-cef4f59c7aed`
Grouped report: `Docs/researches/groups/group-005730-cef4f59c7aed_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlbw-builtins.c`

Purpose: this is a large Clang `CodeGen` regression test for X86 AVX-512BW+VL intrinsics, also exercised under `+avx10.1`. It checks that frontend intrinsic wrappers lower to the expected LLVM IR patterns and that many intrinsics are accepted in `constexpr` evaluation. The `RUN:` lines compile both C and C++, with and without `-fno-signed-char`, and with the experimental constant interpreter, then pipe IR through `FileCheck`.

Important symbols/configuration:
- Includes `immintrin.h` plus `builtin_test_helpers.h`.
- Uses `__m128i`, `__m256i`, `__mmask8/16/32` heavily.
- `CHECK-LABEL` anchors per-wrapper functions; nearby `CHECK:` lines assert exact IR shapes such as `icmp`, `add/sub/mul`, `select`, `shufflevector`, `llvm.masked.load/store`, and target intrinsics like `@llvm.x86.avx512.*`, `@llvm.x86.avx2.*`, `@llvm.x86.sse2.*`, `@llvm.sadd.sat.*`, `@llvm.uadd.sat.*`, `@llvm.abs.*`.
- `TEST_CONSTEXPR(...)` validates constant folding for many intrinsics; helper predicates like `match_v16qi`, `match_v8hi`, `match_v32qu` compare vector results.

Dependencies:
- Depends directly on Clang’s X86 intrinsic headers for API surface and on LLVM IR intrinsic naming/selection.
- Depends on `FileCheck` syntax and test harness macros/helpers from `builtin_test_helpers.h`.
- Target feature coverage is explicit: AVX512BW, AVX512VL, and AVX10.1 must all accept the same source and produce equivalent IR expectations.

Integration role:
- Acts as a wide-spectrum conformance test for Clang builtin lowering in the X86 backend/frontend boundary.
- Confirms masked and maskz forms are generally implemented as core operation + `select`, while some operations must map to specific target intrinsics or generic LLVM saturating/abs/min/max intrinsics.
- Verifies semantic distinctions across signed vs unsigned compares, saturating vs wrapping arithmetic, truncating vs saturating converts, variable/immediate shifts, lane permutations, blends, loads/stores, broadcasts, pack/unpack, `dbsad`, and test-mask/movemask style operations.

Risks:
- Very brittle to intentional IR canonicalization changes: many checks assert exact intrinsic names or exact `shufflevector` masks.
- Monolithic structure makes failures noisy and maintenance expensive; one IR change can require many localized updates.
- `constexpr` coverage checks folding behavior but not runtime machine-code quality.
- Some tests validate generic IR shape rather than final instruction selection, so backend regressions below IR may escape this file.

Study notes:
- The file is organized by intrinsic family rather than helper abstraction; read it as a catalog of lowering patterns.
- Comparison intrinsics show the cleanest mapping: signed/unsigned variant differences become `icmp s*` vs `icmp u*`.
- Masked arithmetic/logical forms usually lower as `op` + `select`; mask-returning compare/test forms use `icmp` and often `and` with the input mask.
- Saturating arithmetic intentionally checks generic LLVM sat intrinsics instead of older x86-specific ones for several unsigned cases.
- Conversion/store families distinguish truncating, signed-saturating, and unsigned-saturating lowering via different `pmov*` intrinsics.
- The permute/shuffle/alignr sections are useful references for lane-local behavior because the `TEST_CONSTEXPR` vectors document intended element selection explicitly.
