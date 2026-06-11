# Research: sources/llvm-project/clang/test/CIR/CodeGen/aapcs-volatile-bitfields.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/aapcs-volatile-bitfields.c`
Purpose: CIR vs LLVM vs old codegen parity test for AAPCS volatile bit-field layout/access. Symbols/config: structs `st1`..`st4`, `clip`, record-layout dumps, `cir.get_bitfield`/`set_bitfield`, volatile load/store width exceptions. Deps/integration: AArch64 target ABI, CIR record layout, old CodeGen layout, and LLVM lowering. Risks/study notes: zero-length bit-fields and container-width exceptions are the hard cases; this file is strongly ABI-sensitive.
