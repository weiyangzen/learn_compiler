# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vlfp16-builtins-constrained.c

Source group: `group-005731-decad369b076`
Grouped report: `Docs/researches/groups/group-005731-decad369b076_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlfp16-builtins-constrained.c`
- Purpose: checks that AVX512VL+AVX512FP16 `sqrt` intrinsics lower to unconstrained or constrained LLVM FP intrinsics depending on floating-point exception mode.
- Configuration: requires `x86-registered-target`; runs in C and C++ on `x86_64-unknown-linux-gnu` for both IR and assembly, once normally and once with `-ffp-exception-behavior=maytrap -DSTRICT=1`; under `STRICT`, `#pragma float_control(except, on)` is enabled to force AST-level exception metadata.
- Important symbols: `test_mm_sqrt_ph`, `test_mm256_sqrt_ph`, `UNCONSTRAINED` vs `CONSTRAINED` `FileCheck` prefixes, expected calls to `@llvm.sqrt.v{8,16}f16` or `@llvm.experimental.constrained.sqrt.v{8,16}f16`, and assembly checks for `vsqrtph`.
- Dependencies: only `immintrin.h`; no helper header is needed because the focus is lowering form, not constexpr folding.
- Integration role: validates that Clang’s constrained-FP pipeline for AVX512FP16 vector intrinsics respects local AST exception state instead of only the global command-line default.
- Risks/study notes: coverage is intentionally narrow but high value; if constrained metadata propagation regresses, this is the kind of frontend test that catches it before backend instruction selection differences mask the issue.
