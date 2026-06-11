# Research: sources/llvm-project/clang/test/CIR/CodeGen/label-values.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/label-values.c`
- Purpose: validates GNU label-address / computed-goto lowering in CIR, CIR-to-LLVM, and direct LLVM for several control-flow shapes.
- Important symbols/configuration: functions `A`-`E`; key ops are `cir.block_address`, `cir.indirect_br`, `cir.label`, and LLVM `blockaddress`/`indirectbr`; runs use `-fclangir`, `-emit-cir`, and `-emit-llvm`.
- Dependencies/integration: exercises ABI-relevant pointer-to-label materialization and branch target lists, including repeated targets (`D`) and insertion-order preservation of blockaddresses (`E`).
- Risks/study notes: this file is mainly about CFG fidelity; the sharp edge is preserving exact indirect-branch destination sets and order, especially when labels are forward-declared, duplicated, or resolved at different times.
