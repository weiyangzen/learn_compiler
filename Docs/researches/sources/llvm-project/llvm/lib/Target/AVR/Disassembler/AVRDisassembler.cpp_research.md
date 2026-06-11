# Research: sources/llvm-project/llvm/lib/Target/AVR/Disassembler/AVRDisassembler.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/Disassembler/AVRDisassembler.cpp`
Purpose: decodes AVR instruction bytes into `MCInst`s, including custom load/store and branch/address decoders.
Important symbols/configuration: register decoder tables, `decodeCallTarget`, relative branch decoders, `decodeMemri`, `decodeLoadStore`, `readInstruction16/32`, `getInstruction()` with AVRTiny-first decode path.
Dependencies: generated `AVRGenDisassemblerTables.inc`, MC disassembler APIs, subtarget feature bits.
Integration role: supports `llvm-objdump`/disassembly flows and round-trip MC functionality.
Risks: custom decoders duplicate encoding knowledge from emitter/backend; instruction-size and byte-order handling must match AVR encoding exactly, especially 32-bit instruction word layout.
Study notes: `decodeLoadStore()` is the interesting hand-written piece because AVR LD/ST encodings are irregular.
