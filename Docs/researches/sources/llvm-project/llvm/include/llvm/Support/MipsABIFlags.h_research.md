# Research: sources/llvm-project/llvm/include/llvm/Support/MipsABIFlags.h

Source group: `group-006235-11ef6d4f2a81`
Grouped report: `Docs/researches/groups/group-006235-11ef6d4f2a81_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/MipsABIFlags.h`
Purpose: constants for the `.MIPS.abiflags` section and related MIPS object attributes. Important symbols: register-size enum `AFL_REG`, ASE bitmask enum `AFL_ASE`, ISA extension enum `AFL_EXT`, `AFL_FLAGS1`, attribute tags, and FP/MSA ABI value enums. Dependencies: none beyond namespaces. Integration role: shared wire-format constants for object-file readers/writers and ABI inspection tools. Risks/study notes: these are external ABI encodings; bitmask and numeric values must remain stable, and comments are the main semantic guide in this header.
