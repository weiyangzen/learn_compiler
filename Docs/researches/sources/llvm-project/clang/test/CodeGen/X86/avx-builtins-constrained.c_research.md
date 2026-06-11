# Research: sources/llvm-project/clang/test/CodeGen/X86/avx-builtins-constrained.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx-builtins-constrained.c`
- Purpose: targeted codegen test for AVX FP intrinsics when `-ffp-exception-behavior=maytrap` is enabled, checking when Clang emits normal LLVM math intrinsics vs `llvm.experimental.constrained.*`.
- Configuration: dual-mode via `STRICT`; `#pragma float_control(except, on)` is used specifically to prove AST-level exception state overrides the command-line default. RUN lines cover C/C++, LLVM IR, and assembly.
- Important symbols: `test_mm256_sqrt_ps/pd` verify constrained vs unconstrained lowering; `test_mm256_round_*` cases distinguish MXCSR-controlled rounding (`llvm.x86.avx.round.*`) from truncation lowering to constrained `trunc`.
- Dependencies: `<immintrin.h>`, x86 AVX target feature, FileCheck prefixes `COMMON`, `UNCONSTRAINED`, `CONSTRAINED`, `CHECK-ASM`.
- Integration role: regression coverage for Clang’s builtin lowering path that must preserve FP exception semantics while still selecting AVX-specific backend intrinsics or instructions.
- Risks/study notes: very sensitive to frontend FP-semantics plumbing and LLVM intrinsic selection; truncation cases are especially useful because they show mixed lowering behavior inside one family of intrinsics.
