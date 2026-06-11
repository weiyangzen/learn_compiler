# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminnmaq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminnmaq.c`
Purpose: tests floating-point “min number of absolute values” intrinsics with strict/non-strict FP and masked forms. Important configuration matches `vmaxnmaq.c`: dual-mode compilation, `CHECK-NOSTRICT` using `llvm.fabs.*` plus `llvm.minnum.*`, and `CHECK-STRICT` using `llvm.arm.mve.vminnm*` / `vminnma.predicated.*`. Dependencies are `arm_mve.h`, strict-FP flags, predicate conversion, and backend attribute propagation. Integration role: this is the min-side counterpart to `vmaxnmaq.c`, ensuring frontend lowering of absolute min-number semantics respects FP mode. Risks: as with the max file, strictness alters both intrinsic choice and attributes, so partial regressions are possible even if the visible operation stays “min”. Study note: the file is structurally repetitive by design; the interesting part is the strict/non-strict delta, not the function bodies.
