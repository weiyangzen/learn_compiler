# Research: sources/llvm-project/lldb/include/lldb/Core/Opcode.h

## Purpose
`Opcode.h` defines `Opcode`, a compact value object for storing decoded instruction bytes or integer opcodes with target byte-order metadata.

## Important APIs/Data Structures
`Opcode::Type` distinguishes invalid, 8/16/32/64-bit integer opcodes, two-word Thumb-style 16_2 opcodes, variable RISC-V 16/32 tuple bytes, and generic byte sequences. The object stores byte order, type, and a union containing integer forms or up to 16 bytes plus length.

## Control Flow
Constructors and setters establish type, data, and byte order. Integer getters return widened values when valid and perform endian swapping relative to host order. Byte getters expose data only for byte-sequence types. `Dump` formats the opcode and `GetData` writes memory-layout bytes into a `DataExtractor`.

## Dependencies
The header depends on LLDB byte-order enums, `endian::InlHostByteOrder`, LLVM `byteswap`, `DataExtractor`, `Stream`, and `SBInstruction` friendship.

## Integration Points
Disassemblers and emulators store each instruction's raw opcode in this class. Public API wrappers such as `SBInstruction` can access protected byte data.

## Risks
`DoSetOpcodeBytes` asserts that length fits in 16 bytes; unsupported wider encodings would fail. Integer getters return caller-supplied invalid sentinels when the stored type is incompatible, so misuse can silently look like a real max-value opcode.

## Test/Build Signals
Tests should cover all opcode types, endian swap behavior, byte-size reporting, invalid sentinel returns, byte-sequence length limits, dump alignment, and `GetData` memory layout.
