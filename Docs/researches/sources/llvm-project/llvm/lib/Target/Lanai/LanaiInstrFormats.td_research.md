# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrFormats.td

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrFormats.td`
Purpose: declarative encoding layer for Lanai instruction formats in TableGen. Important symbols: base `InstLanai` plus concrete format classes `InstRI`, `InstRR`, `InstRM`, `InstRRM`, `InstBR`, `InstBRR`, `InstSCC`, `InstSLS`, `InstSLI`, `InstSPLS`, `InstSpecial`, and `Pseudo`; many include detailed ISA comments documenting flag semantics, delay slots, and field meanings. Dependencies/integration: consumed by `LanaiInstrInfo.td` to define actual instructions, by encoder/decoder generation, and by scheduler annotations (`Sched<[...]>`, itinerary classes). Risks/study notes: comments are effectively ABI/ISA spec; post-encoder hooks (`adjustPqBits...`) mean final `P/Q` bits are not fully determined by raw operands, so encoding logic must stay synchronized with MC emitter and combiner passes.
