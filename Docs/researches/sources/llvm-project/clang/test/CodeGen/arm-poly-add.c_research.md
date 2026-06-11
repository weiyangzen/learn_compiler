# Research: sources/llvm-project/clang/test/CodeGen/arm-poly-add.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-poly-add.c`
- Purpose: validates that NEON polynomial “add” intrinsics are lowered as bitwise XOR over lane storage, matching polynomial-field semantics rather than integer addition.
- Important symbols/configuration: `#include <arm_neon.h>`; `RUN` uses ARMv8.2-A AArch32 with `+neon`, hard float ABI, and IR cleanup passes. Tested wrappers: `test_vadd_p8/p16/p64` and `test_vaddq_p8/p16/p64`.
- Dependencies and lowering shape: `p8` lowers directly to `xor` on `<8 x i8>`/`<16 x i8>`; `p16` and `p64` families bitcast through byte vectors, XOR there, then bitcast back. This proves the operation is lane-bitwise and type-preserving.
- Integration role: checks Clang’s ARM NEON builtin mapping for polynomial types, especially that `poly16_t`/`poly64_t` are treated as opaque bit patterns in IR.
- Risks: dependent on `mem2reg,sroa` producing a canonical bitcast/XOR form. The commented `poly128_t` block documents visible lack of AArch32 support rather than testing it.
- Study notes: polynomial vector tests are valuable because they look like integer vectors in IR; the XOR is the distinguishing semantic signal.
