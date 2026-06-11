# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vadc.c

Source group: `group-005742-d8fdda536ec5`
Grouped report: `Docs/researches/groups/group-005742-d8fdda536ec5_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vadc.c`
Purpose: verifies add-with-carry and subtract-with-carry lowering, including carry-in/carry-out plumbing and predicated inactive-lane variants. The important symbols are `vadciq`/`vadcq` and `vsbciq`/`vsbcq`; the checks show that carry state is encoded in bit 29 of the scalar flags word passed to `llvm.arm.mve.vadc.*` or `vsbc.*`, then extracted, shifted, masked, and stored back through the user pointer. Dependencies are `<arm_mve.h>`, `llvm.arm.mve.vadc.*`, `vsbc.*`, and `pred.i2v.*`; unlike simpler vector arithmetic, these tests also exercise memory side effects on the carry pointer. Integration role: this file pins down ABI-relevant frontend behavior for ACLE intrinsics that combine vector results with scalar status propagation, which is easy to break if flag encoding changes. Risks/study notes: the tests are especially valuable because the carry protocol is not obvious from the C signature alone; study the shift-by-29 pattern to understand how Clang bridges ACLE carry semantics into LLVM IR.
