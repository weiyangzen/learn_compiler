# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmaxnmq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmaxnmq.c`
Purpose: tests floating-point max-number intrinsics directly, with plain, `_m`, and `_x` variants under strict and non-strict FP modes. Important symbols are `vmaxnmq_*`, `vmaxnmq_m_*`, `vmaxnmq_x_*`, and the split between generic `llvm.maxnum.*` in non-strict mode and target-specific `llvm.arm.mve.vmaxnm*` / predicated `llvm.arm.mve.max.predicated.*` in strict mode. Dependencies are the same strict-FP toolchain knobs as `vmaxnmaq.c`, plus predicate conversion intrinsics. Integration role: it is the non-absolute companion to `vmaxnmaq.c`, ensuring both frontend overloading and floating-point semantics are preserved across mode changes. Risks: the predicated forms rely on an integer mode operand inside `max.predicated.*`; if that convention changes, these tests fail broadly. Study note: compare with `vminnmq.c` to see the symmetric min/max structure and reuse of the same backend predicated family.
