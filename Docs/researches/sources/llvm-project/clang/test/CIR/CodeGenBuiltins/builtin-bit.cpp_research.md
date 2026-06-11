# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bit.cpp`
- Purpose: broad scalar builtin test matrix for bit/count/rotate primitives on x86_64, covering CIR custom ops and the LLVM intrinsics they should map to.
- Important symbols: `cir.clrsb`, `cir.ctz`, `cir.clz`, `cir.ffs`, `cir.parity`, `cir.popcount`, `cir.bitreverse`, `cir.byte_swap`, and `cir.rotate`; the checks show expected LLVM expansions such as `ctlz/cttz/ctpop`, `fshl/fshr`, and explicit `ffs` lowering through `cttz + 1 + zero select`.
- Dependencies/integration/risk/study notes: this file is effectively the builtin-to-CIR opcode catalog for integer bit ops, including `u128` gated on `__SIZEOF_INT128__`; notable risks are type-width mismatches, incorrect sign/zero extension, and CIR-vs-OGCG differences around rotate-amount canonicalization.
