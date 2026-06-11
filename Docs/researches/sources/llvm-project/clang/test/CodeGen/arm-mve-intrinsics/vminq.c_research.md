# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vminq.c`
Purpose: verifies integer vector minimum intrinsics for signed/unsigned types and predicated `_m`/`_x` forms. Important symbols are `vminq_*`, `vminq_m_*`, `vminq_x_*`; unpredicated functions lower to `icmp` + `select`, while predicated ones call `llvm.arm.mve.min.predicated.*` with signedness encoded as an integer operand. Dependencies are `arm_mve.h`, `+mve.fp`, and predicate conversion helpers. Integration role: this is the baseline min counterpart to `vmaxq.c`, useful for checking signedness propagation through generic and predicated lowering. Risk: the last function is visibly inconsistent: `test_vminq_x_s32` returns `uint32x4_t` and the non-polymorphic branch calls `vminq_x_u32`, so the function name/check label do not match the typed intrinsic being exercised. Study note: aside from that mismatch, the file is a straightforward template for how MVE compares map to generic LLVM vector compares.
