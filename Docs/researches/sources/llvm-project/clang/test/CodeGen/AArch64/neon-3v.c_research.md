# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-3v.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-3v.c`
Purpose: exhaustive CodeGen coverage for basic 3-operand NEON bitwise intrinsics on AArch64: `vand*`, `vorr*`, `veor*`, `vbic*`, and `vorn*` across signed/unsigned integer element types and 64/128-bit vector widths. Important configuration is `%clang_cc1 -triple aarch64 -target-feature +neon`, plus `opt -passes=mem2reg`, with `FileCheck` asserting direct LLVM IR patterns such as `and`, `or`, `xor`, and synthesized `xor ... -1` for complement-based ops. Dependency surface is minimal: `arm_neon.h`, the AArch64/ARM registered targets, and LLVM IR canonicalization stable enough to preserve these simple forms. Integration role: this is a front-end lowering contract test proving ACLE wrappers map to generic vector IR rather than opaque target intrinsics for these operations. Risks/study notes: the file is intentionally repetitive and brittle to IR syntax changes; `vbic`/`vorn` are especially useful to study because they show Clang lowers “with inverted rhs” semantics explicitly instead of relying on a distinct LLVM intrinsic.
