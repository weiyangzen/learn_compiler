# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-constraint.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-matching-constraint.c`
This test checks matching-constraint handling with a fixed register variable bound to `r0`. The important case is `"=&r"(__sc_0)` plus matching input `"0"(__sc_0)`, and the FileCheck ensures the emitted asm signature is `=&{r0},{r0}` without incorrectly propagating early-clobber semantics to the input. It integrates parser/constraint lowering with PPC register naming; the risk is subtle miscompilation from bad matching-operand modeling.
