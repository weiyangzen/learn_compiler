# Research: sources/llvm-project/clang/test/CodeGen/windows-struct-abi.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-struct-abi.c`
Windows i686 struct ABI test for small homogeneous float aggregates. `return_f1/f2/f4` and `receive_f1/f2/f4` verify when structs are scalarized into integer/float returns/params versus `sret`; integration role is ABI lowering thresholds, with clear study value in the transition from 2-float direct return to 4-float indirect return.
