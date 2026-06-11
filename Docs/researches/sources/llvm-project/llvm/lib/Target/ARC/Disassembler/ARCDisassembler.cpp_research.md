# Research: sources/llvm-project/llvm/lib/Target/ARC/Disassembler/ARCDisassembler.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/Disassembler/ARCDisassembler.cpp`
Implements ARC disassembly from bytes to `MCInst`. It contains byte readers for 16/32/48/64-bit encodings, operand decoders, symbolic branch-target helpers, and the `MCDisassembler` subclass.

Important behavior:
- ARC instruction width is inferred from bits in `Bytes[1]`; 32-bit classes may then upgrade to 64-bit, and 16-bit classes may upgrade to 48-bit LImm forms.
- Custom decoders support signed immediates, cyclic compact immediates, register classes, memory operands, compact move h-reg forms, and special LImm load/store layouts.
- Branch decoders try to attach symbolic operands relative to PC before falling back to raw immediates.

Dependencies:
- Uses generated decoder tables from `ARCGenDisassemblerTables.inc`.
- Must match format/decoder names from `ARCInstrFormats.td`.

Risks / study notes:
- Some helpers cast 64-bit instruction chunks down to unsigned locals (`LImm` in certain decoders), so reading exact width assumptions matters.
- Endianness/word-swap handling is ARC-specific and encoded manually in the read helpers.
