# Research: sources/llvm-project/clang/test/CodeGen/CSKY/csky-soft-abi.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-soft-abi.c`
- Purpose: parallel to the hard-ABI file but asserts soft-float ABI behavior, notably that complex FP arguments are coerced into GPR-backed integer aggregates instead of dedicated FPR passing.
- Important symbols/integration: same family of struct/complex/stack tests as the hard-ABI file, with the key changed expectation on `f_doublecomplex`. Risk: because the files are intentionally similar, divergence bugs can hide in only one ABI mode; comparing the complex-number sections is especially useful.
