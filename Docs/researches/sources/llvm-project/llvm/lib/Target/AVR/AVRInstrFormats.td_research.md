# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRInstrFormats.td

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrFormats.td`
- Purpose: reusable TableGen instruction encoding format library for AVR 16-bit/32-bit instructions and pseudos.
- Important symbols/configuration: `AVRInst`, `AVRInst16`, `AVRInst32`, and many encoding templates such as `FRdRr`, `FRdK`, `FSTLD`, `FSTDLDD`, `FBRk`, `F32BRk`, `F32DM`. Pseudo base classes like `Pseudo`, `SelectPseudo`, `ShiftPseudo`, `StorePseudo`, `ExtensionPseudo` attach backend behavior flags like `usesCustomInserter`, `Defs`, `Uses`, and `hasSideEffects`.
- Integration role: these classes are the encoding and semantic scaffolding used by `AVRInstrInfo.td`; generated instruction descriptors from these definitions drive `AVRInstrInfo`, lowering patterns, disassembly, and assembler emission.
- Dependencies: TableGen `Instruction` base class plus generated encoder/decoder support. Some formats declare `DecoderMethod`/`PostEncoderMethod`, so assembler/disassembler code elsewhere must implement those hooks.
- Risks: many AVR encodings are irregular, and this file encodes those irregularities in bitfield templates. Formats with manual encoder/decoder hooks (`FSTLD`, `memri`-related users) are especially sensitive to operand ordering and bit placement.
- Study notes: understand this file before reading `AVRInstrInfo.td`; it explains why many AVR instructions are defined as aliases or pseudos instead of direct one-to-one encodings.
