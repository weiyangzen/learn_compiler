# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-constrained.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-constrained.c`
- Purpose: verifies z15 vector conversions under strict FP exception semantics use constrained LLVM intrinsics instead of ordinary `sitofp`/`fptosi` style IR.
- Important symbols: `test_core` covers endian-reversing/reordering fused forms; `test_float` covers `vec_double`, `vec_float`, `vec_signed`, `vec_unsigned`.
- Configuration: same zvector options as other suites plus `-target-cpu z15` and `-ffp-exception-behavior=strict`.
- Dependencies: `<vecintrin.h>` and `llvm.experimental.constrained.*` intrinsics; asm checks ensure constrained IR still selects normal z15 instructions (`vcdgb`, `vcefb`, `vclfeb`, etc.).
- Integration role: regression coverage for the front end’s strict-FP lowering path on SystemZ vector builtins.
- Risks: constrained intrinsic metadata shape is intentionally checked loosely, but any change in strict-FP policy or intrinsic naming will require test updates.
- Study notes: compare directly against `builtins-systemz-zvector3.c` to see exactly which conversions become constrained.
