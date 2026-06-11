# Research: sources/llvm-project/llvm/lib/Target/Hexagon/Hexagon.td

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/Hexagon.td`
- Purpose: master TableGen description of the Hexagon target: features, predicates, instruction mappings, included target description fragments, processor models, parser/writer declarations, and the final `Target` definition.
- Important symbols/configuration: subtarget features for architecture versions, HVX variants/lengths, audio/ZReg/qfloat/IEEE FP, packet/new-value/memops/small-data/mem_noshuf/cabac, and tinycore. Predicates couple codegen conditions with assembler predicates. `InstrMapping` definitions encode relationships for predication, `.new` forms, new-value stores, address-mode conversions, reg-vs-imm forms, and pseudo/real mappings. Processor models enumerate `generic`, `hexagonv5` through `hexagonv81`, plus tinycore variants.
- Dependencies: includes a large chain of Hexagon `.td` fragments for schedules, registers, operands, instruction formats, mappings, intrinsics, patterns, and calling conventions. The CMake file turns this into many generated `.inc` files consumed across parser/disassembler/codegen.
- Integration role: authoritative source for TableGen-generated matcher tables, instruction info, disassembler tables, register info, assembler parser configuration, and processor feature sets.
- Risks: high fan-out. Small field or predicate changes can alter matching, encoding, scheduling, and feature gating simultaneously. Mapping definitions rely on stable field naming across instruction records. Processor feature lists are hand-maintained and easy to misconfigure.
- Study notes: for architecture/feature questions, start here. For parser/disassembler behavior, pay attention to `HexagonAsmParser`, `HexagonAsmParserVariant`, `HexagonAsmWriter`, and feature predicates like `HasMemNoShuf`.
