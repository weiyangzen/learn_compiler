# Research: sources/llvm-project/clang/test/CodeGen/arc/arguments.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arc/arguments.c`
Purpose: ABI characterization test for ARC target argument/return lowering across scalars, small structs/unions/bitfields, complex numbers, and register pressure cases. Important symbols/config: many functions `f0`-`f10`, `cplx1`-`cplx7`, `st2`-`st5`, `inreg`, `sret`, and struct coercions; integration is ARC calling convention lowering in Clang CodeGen. Risks/study notes: register allocation thresholds for aggregate coercion are target-specific and easily disturbed by ABI tweaks.
