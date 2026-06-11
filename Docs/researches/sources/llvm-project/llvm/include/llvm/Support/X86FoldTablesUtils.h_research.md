# Research: sources/llvm-project/llvm/include/llvm/Support/X86FoldTablesUtils.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/X86FoldTablesUtils.h`
Defines bitfield constants used by X86 fold/unfold tables for register-memory opcode transformations. Important configuration is the packed layout: operand index bits, forward/reverse suppression flags, load/store flags, alignment encoding (`TB_ALIGN_*`), and broadcast encoding (`TB_BCAST_*`). It integrates as shared metadata between table producers and consumers; risk is that these are raw anonymous-enum bit encodings, so any bit-layout change is an ABI/data-format change for generated tables.
