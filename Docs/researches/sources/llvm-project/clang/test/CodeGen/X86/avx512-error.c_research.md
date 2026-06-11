# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512-error.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512-error.c`
Purpose: verifies feature-gating diagnostics for AVX-512 builtins and intrinsics, especially that local `target(...)` attributes enable otherwise unavailable operations.

Important symbols/configuration: `RUN:` uses `-verify` with `+avx512bw` and `+avx10.1`. `k64_verify_1`/`k64_verify_2` ensure `_knot_mask64` is accepted. `zmm_verify_ok` uses `__attribute__((target("avx512bw")))` and calls `__builtin_ia32_sqrtpd512(..., _MM_FROUND_CUR_DIRECTION)`. `zmm_error` calls the same builtin without required target support and expects `needs target feature avx512f`.

Dependencies/integration role: depends on `<immintrin.h>` and Clang’s `-verify` diagnostic harness. It exercises the frontend’s target-feature checking, not runtime behavior or backend code quality.

Risks: the test mixes AVX512BW and an AVX512F builtin, so it is sensitive to how Clang models implied/required features and AVX10.1 compatibility. Diagnostic text is part of the contract here, so wording changes can break the test.

Study notes: useful for understanding that builtin availability is enforced per function target context, and that mask intrinsics may have looser requirements than full zmm arithmetic builtins.
