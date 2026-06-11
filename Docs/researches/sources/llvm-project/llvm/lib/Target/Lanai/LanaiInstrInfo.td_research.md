# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.td

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.td`
Purpose: full TableGen instruction set description, patterns, custom SDNodes, operands, addressing patterns, pseudo ops, aliases, and instruction properties. Important symbols: Lanai custom SDNodes (`Call`, `RetGlue`, `LanaiSetFlag`, `LanaiBrCC`, `LanaiSelectCC`, `LanaiSetCC`, `LanaiHi/Lo/Small`, `LanaiAdjDynAlloc`), operand classes (`MEMri`, `MEMrr`, `MEMspls`, `pred`, `CCOp`), ALU/load/store/branch/select/call/return definitions, and pattern rules for immediates and symbol materialization. Dependencies/integration: drives generated opcode enums, assembler/parser behavior, instruction selection patterns, predicate verifier, and MC encoding helpers. Risks/study notes: this file encodes many backend invariants implicitly, especially which instructions define/use `SR`, how small/hi/lo relocations are materialized, and how pseudo stack/call nodes map into real machine ops.
