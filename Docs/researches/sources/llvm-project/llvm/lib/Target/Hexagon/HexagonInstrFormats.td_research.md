# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrFormats.td

Source group: `group-006511-37c11ba82aaf`
Grouped report: `Docs/researches/groups/group-006511-37c11ba82aaf_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonInstrFormats.td`
- Purpose: defines the TableGen schema for Hexagon instruction formats, addressing modes, memory-access sizes, opcode containers, common instruction classes, pseudo classes, and duplex-instruction encoding layout.
- Important symbols/configuration: `AddrModeType` and `MemAccessSize` are compact enums whose numeric values must match runtime C++ definitions in `HexagonBaseInfo.h`. `OpcodeHexagon` and `OpcodeDuplex` define raw instruction bit layouts. `InstHexagon` is the main metadata carrier, packing a large `TSFlags` bitfield for ISA type, packetization, predication, new-value behavior, extender behavior, addressing mode, memory size, FP/HVX properties, and relation-model strings. Derived classes such as `LDInst`, `STInst`, `Pseudo`, `PseudoM`, `Endloop`, and `InstDuplex` specialize common cases.
- Dependencies: relies on LLVM TableGen `Instruction`, Hexagon itinerary classes, `IType`, and downstream code that interprets `TSFlags`. It also includes `HexagonInstrFormatsV65.td` for version-specific additions.
- Integration role: this is effectively the backend’s instruction-format schema. TableGen-generated encoder/decoder/matcher data and runtime Hexagon backend code depend on these field assignments staying stable and semantically aligned with `MCTargetDesc/HexagonBaseInfo.h`.
- Risks: the file is highly coupled to external bitfield consumers; comments repeatedly note “must match” C++ runtime definitions. A wrong `TSFlags` bit position or enum value can silently corrupt codegen, scheduling, MC decoding, or relocation/model logic. The deliberate omission of parse bits from opcode-space generation is another non-obvious contract.
- Study notes: treat `InstHexagon` as the central map of Hexagon instruction metadata. When reading patterns elsewhere, come back here to decode `TSFlags`, addressing mode encoding, pseudo-vs-real instruction distinctions, and the meaning of relation-model helper strings like `BaseOpcode`, `PredSense`, and `isNT`.
