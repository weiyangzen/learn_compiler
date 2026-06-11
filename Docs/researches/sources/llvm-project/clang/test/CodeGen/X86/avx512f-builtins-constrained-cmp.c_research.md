# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained-cmp.c

Source group: `group-005726-936a38807acf`
Grouped report: `Docs/researches/groups/group-005726-936a38807acf_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained-cmp.c`
- Purpose: exhaustive mapping test for AVX-512F compare-mask intrinsics under strict FP mode, focusing on compare predicate immediates and rounding/SAE flags.
- Configuration: single `RUN:` with `-ffp-exception-behavior=strict`, `+avx512f`, emitted LLVM IR checked by `FileCheck`.
- Important symbols: `_mm512_cmp_round_ps_mask`, `_mm512_mask_cmp_round_ps_mask`, `_mm512_cmp_ps_mask`, `_mm512_mask_cmp_ps_mask`, and the full parallel `pd` family. Every `_CMP_*` predicate from 0 through 31 is exercised explicitly.
- Dependencies: `<immintrin.h>` only.
- Integration role: confirms Clang encodes compare predicates as the correct immediate operand to `@llvm.x86.avx512.mask.cmp.{ps,pd}.512`, and that round/no-exception variants pass the expected final immediate (`i32 8` here for `_MM_FROUND_NO_EXC`) instead of changing to constrained generic FP compares.
- Risks: repetitive but valuable for preventing off-by-one predicate bugs in headers or builtin lowering. Because it only checks one lowering form, backend instruction selection errors beyond intrinsic selection are outside scope.
- Study notes: this file shows that AVX-512 compare intrinsics stay target-specific even in strict FP mode; unlike sqrt/conversion tests, the strictness here is represented by the instruction’s control immediate, not by `llvm.experimental.constrained.*` intrinsics.
