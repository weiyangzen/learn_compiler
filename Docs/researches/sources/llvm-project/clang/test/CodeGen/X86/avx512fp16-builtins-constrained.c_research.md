# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained.c

Source group: `group-005727-0cc24dde53e9`
Grouped report: `Docs/researches/groups/group-005727-0cc24dde53e9_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained.c`
Purpose: verify that FP16 sqrt builtins use constrained LLVM intrinsics under strict exception semantics, while still producing the same assembly.

Important symbols/configuration:
- `STRICT` plus `#pragma float_control(except, on)` is used to override the global floating-point mode.
- `RUN` lines test C and C++, LLVM IR and assembly, with and without `-ffp-exception-behavior=maytrap`.
- Functions covered: `_mm_sqrt_sh`, `_mm_mask_sqrt_sh`, `_mm_maskz_sqrt_sh`, `_mm512_sqrt_ph`, `_mm512_mask_sqrt_ph`, `_mm512_maskz_sqrt_ph`.

Dependencies:
- `<immintrin.h>`.
- Generic LLVM sqrt intrinsics and `llvm.experimental.constrained.sqrt.*`.
- x86 assembly checks for `vsqrtsh` / `vsqrtph`.

Integration role:
- Proves the frontend threads FP exception behavior into builtin lowering.
- Confirms masked scalar/vector wrappers are built around the constrained/unconstrained sqrt result without changing final instruction selection.

Risks:
- The test is IR-shape-sensitive and depends on exact intrinsic selection.
- Visible issue: comments use `COMMONIR` prefixes, but the `RUN` lines only request `COMMON`, `UNCONSTRAINED`, `CONSTRAINED`, and `CHECK-ASM`. As written, the `COMMONIR` checks appear inactive.

Study notes:
- Unconstrained mode expects `llvm.sqrt.*`; strict mode expects `llvm.experimental.constrained.sqrt.*`.
- Scalar `_sh` forms operate on lane 0 and reconstruct the vector.
- Masked vector forms are expressed as `bitcast mask -> <N x i1>` plus `select`.
