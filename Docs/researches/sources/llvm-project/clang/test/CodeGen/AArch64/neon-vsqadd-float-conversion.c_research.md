# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-vsqadd-float-conversion.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-vsqadd-float-conversion.c`
- Purpose: verifies that floating literals passed to unsigned saturating add intrinsics are accepted via implicit conversion to signed integer operands where the API expects them.
- Configuration: `+neon`, `mem2reg,dce`; checks inspect final IR for scalar and vectorized intrinsic calls.
- Important symbols: `test_vsqadd{b,h,s,d}_u{8,16,32,64}`; expected LLVM intrinsics are `llvm.aarch64.neon.usqadd.*`.
- Dependencies: `<arm_neon.h>` and Clang’s constant-conversion diagnostics/semantics.
- Integration role: documents frontend acceptance behavior, then ensures the converted constants reach the correct saturating-add intrinsic form.
- Risks: narrow scope; only constant `-1.0f` is tested, so broader conversion behavior is not exercised here.
- Study notes: the byte/halfword forms are lowered by inserting scalars into small vectors and extracting lane 0, while 32/64-bit forms call scalar LLVM intrinsics directly.
