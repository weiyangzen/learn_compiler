# Research: sources/llvm-project/llvm/include/llvm/Support/ARMEHABI.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ARMEHABI.h`
Collects ARM EHABI constants: exception index entry kinds, `EXIDX_CANTUNWIND`, unwind opcode bit patterns, and predefined personality routine indices. It has no behavior, but its numeric constants are integration glue for unwind table emitters/parsers and must exactly match ARM EHABI encodings. Study note: `UNWIND_OPCODE_REFUSE` and `UNWIND_OPCODE_POP_REG_MASK_R4` share `0x8000`; the actual meaning depends on full bit-pattern constraints.
