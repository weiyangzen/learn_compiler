# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2-constrained.c

Source group: `group-005718-20aab3b53257`
Grouped report: `Docs/researches/groups/group-005718-20aab3b53257_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2-constrained.c`

- Purpose: regression test for newer `z14` floating-point/vector builtins under strict FP semantics, ensuring Clang emits constrained LLVM intrinsics instead of unconstrained math/compare operations when `-ffp-exception-behavior=strict` is enabled.
- Important symbols/configuration: `-target-cpu z14`, `-ffp-exception-behavior=strict`, `-fzvector`, `-flax-vector-conversions=none`; uses `vector float`/`vector double` plus a small set of integer/mask types; functions are `test_core`, `test_compare`, and `test_float`.
- Dependencies and lowering surface: depends on `<vecintrin.h>` and checks `llvm.experimental.constrained.fcmp`, `fcmps`, `fma`, `sqrt`, `fpext`, `fptrunc`, `sitofp`, `uitofp`, `fptosi`, `fptoui`, `ceil/floor/trunc/nearbyint/rint/roundeven` alongside SystemZ-specific `llvm.s390.vf*` and `vftci*` intrinsics; assembly expectations include z14 FP vector mnemonics like `vfmaxsb`, `vfminsb`, `vfmasb`, `vfnmasb`, `vfsqsb`, `vfisb`, `vldeb`, `vledb`.
- Integration role: complements the z13 file by pinning the strict-FP ABI/codegen behavior for the zvector header on hardware with single-precision vector FP support, especially where exception/rounding semantics must survive optimization.
- Risks and study notes: the main fragility is metadata-sensitive constrained IR and exact opcode choice for compare/rounding instructions; study this file as the “strict FP delta” from the unconstrained suite, especially compare lowering, fused operations with explicit negation patterns, and the float-only z14 additions absent from the earlier test.
