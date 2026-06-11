# Research: sources/llvm-project/clang/test/CodeGen/pointer-overflow.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pointer-overflow.c`
Purpose: tests that `-fwrapv-pointer` disables `inbounds`/`nuw` on GEPs for pointer increments and struct-member access, while other overflow flags do not. Important symbols are global `P`, struct `S`, and functions `test`, `test_struct`, `test_struct_bitfield`; dependencies are Darwin target and pointer-overflow mode flags. Integration role: this safeguards UB-contract lowering around pointer arithmetic; risk is target-independent but tightly coupled to exact GEP flags.
