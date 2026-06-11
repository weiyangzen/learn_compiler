# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminnmq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminnmq.c`
Purpose: tests floating-point min-number intrinsics directly, with plain, masked, and `_x` forms under strict and non-strict FP modes. Important symbols are `vminnmq_*`, `vminnmq_m_*`, `vminnmq_x_*`; non-strict mode uses `llvm.minnum.*`, while strict mode switches to `llvm.arm.mve.vminnm*` or predicated `llvm.arm.mve.min.predicated.*`. Dependencies are the strict-FP compilation flags, `arm_mve.h`, and predicate conversion intrinsics. Integration role: it complements `vmaxnmq.c` and verifies that masked forms preserve either explicit inactive values or `undef` passthrough. Risks: exact attribute and predicate lowering are part of the contract, not just the selected opcode. Study note: the plain/unmasked forms are the simplest demonstration of Clang’s choice between generic LLVM FP intrinsics and target intrinsics based on FP strictness.
