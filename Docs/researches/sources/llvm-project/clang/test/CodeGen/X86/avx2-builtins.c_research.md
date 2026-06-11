# Research: sources/llvm-project/clang/test/CodeGen/X86/avx2-builtins.c

Source group: `group-005725-845372dd3a65`
Grouped report: `Docs/researches/groups/group-005725-845372dd3a65_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx2-builtins.c`
Purpose: exhaustive Clang CodeGen coverage for AVX2 intrinsics, validating both emitted LLVM IR patterns and constant-evaluation behavior. The `RUN:` matrix spans C/C++, x86/x86_64, signed-char modes, and the experimental constant interpreter, so this file is both a lowering test and a constexpr regression suite.

Important symbols/configuration: includes `<immintrin.h>` and `builtin_test_helpers.h`; every `test_mm*`/`test_mm256*` wrapper maps one intrinsic to expected IR via `CHECK`. `TEST_CONSTEXPR(...)` verifies compile-time semantics for many operations. Coverage includes arithmetic, saturating ops, blends/shuffles, broadcasts, sign/abs/min/max, widening/narrowing conversions, lane insert/extract, gathers, maskload/store, shifts (immediate and variable), pack/unpack, stream loads, and special cases like movemask and permutes. Some checks intentionally require generic IR (`llvm.abs`, `llvm.[su][add|sub].sat`, `vector.reduce`-style shuffles, plain `add/sub/and/or/xor`) rather than legacy x86 intrinsics.

Dependencies/integration role: depends on Clang headers exposing AVX2 intrinsics and on FileCheck-based LLVM IR matching. It also cross-links conceptually to `llvm/test/CodeGen/X86/avx2-intrinsics-fast-isel.ll` via the note at top, so it helps keep frontend lowering aligned with backend expectations.

Risks: very broad surface area means brittle maintenance if IR canonicalization changes. Many checks pin exact `shufflevector` masks and intrinsic names, so backend/frontend refactors can cause large churn. The x86 vs x64 gather checks show ABI-sensitive differences in passthrough/zeroinitializer handling; regressions there are subtle. The constexpr tests also implicitly lock down immediate truncation, lane-local behavior, and saturation semantics.

Study notes: read it as a catalog of Clang’s preferred AVX2 lowering rules. The most informative clusters are: generic-IR preferences over x86-specific intrinsics, exact lane behavior for 128-bit sublanes inside 256-bit vectors, mask semantics for gathers/load-store, and immediate handling for extract/insert/shift/align operations.
