# Research: sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/HexagonDisassembler.cpp

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/Disassembler/HexagonDisassembler.cpp`
- Purpose: MC disassembler for Hexagon packets and standalone instructions, including duplex decoding, constant extenders, new-value consumer resolution, and packet validation.
- Important symbols/configuration: `HexagonDisassembler` stores `MCII`, `CurrentBundle`, `CurrentExtender`, and `CurrentInstruction`. Core methods are `makeBundle`, `getInstruction`, `getInstructionBundle`, `getSingleInstruction`, `remapInstruction`, and `onSymbolStart`. Many static decoder helpers map encoded register/immediate fields into MC operands.
- Dependencies: uses `HexagonMCInstrInfo`, `HexagonMCChecker`, generated decoder tables from `HexagonDepDecoders.inc` and `HexagonGenDisassemblerTables.inc`, and generic `MCDisassembler` infrastructure.
- Integration role: registered in `LLVMInitializeHexagonDisassembler()`. It decodes packets as validated `Hexagon::BUNDLE`s, exposes either whole-bundle or one-instruction-at-a-time APIs, resets bundle state at symbol boundaries, and converts some raw encodings into nicer mapped opcodes (`allocframe`, `return`, `deallocframe` forms).
- Risks: statefulness matters. `getInstruction` depends on cached bundle state across calls, and `onSymbolStart` exists specifically to avoid bad cross-label packet assembly. Decoder tables and manual register tables are hard-coded and must stay synchronized with TableGen and target register definitions. New-value lookback logic is subtle and architecture-specific.
- Study notes: the three key flows are packet assembly (`makeBundle`), duplex/non-duplex decode in `getSingleInstruction`, and new-value operand repair after decode. Compare `remapInstruction` here with opcode remapping in the parser and asm printer.
