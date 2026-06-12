# Research: sources/llvm-project/lldb/source/Core/Opcode.cpp

## Purpose
`Opcode.cpp` implements formatting and data extraction for LLDB's `Opcode` representation. It converts internal instruction storage into human-readable hex text and into a `DataExtractor` with the appropriate byte order, including special handling for instruction encodings whose logical order differs from their stored bytes.

## Important APIs/Data Structures
- `Opcode::Dump(Stream *s, uint32_t min_byte_width)` prints opcode bytes or integer forms for all `Opcode::Type` variants and pads output to a requested minimum width.
- `Opcode::GetDataByteOrder` returns an explicit byte order if set, host byte order for fixed-width integer encodings, or invalid for invalid/raw-byte cases without an explicit order.
- `Opcode::GetData(DataExtractor &data)` builds a `DataBufferHeap` from opcode bytes, applies endian swapping when needed, sets the extractor byte order, and returns the byte count.
- Internal union-like state is accessed as `m_data.inst8`, `inst16`, `inst32`, `inst64`, and `m_data.inst.bytes/length`.
- Special opcode types include `eType16_2` for 32-bit Thumb-style halfword ordering and `eType16_32Tuples` for byte sequences formatted as words or halfwords.

## Control Flow
`Dump` records the stream byte count, switches on `m_type`, emits the appropriate representation, and pads with spaces if the emitted width is less than `min_byte_width`. Fixed widths print with `0x` prefixes except tuple/raw-byte formats, which print space-separated byte groups.

`GetDataByteOrder` returns `m_byte_order` when it is valid. Otherwise, fixed scalar instruction types default to host byte order, while invalid and raw byte formats return `eByteOrderInvalid`.

`GetData` computes the byte size, then chooses a buffer pointer. If no endian swap is required, most types use `GetOpcodeDataBytes`, but `eType16_2` rearranges halfwords. If swapping is required, scalar integer types are byte-swapped into a local buffer, `eType16_2` gets a distinct halfword byte reversal, and tuple/raw-byte encodings are passed through. A non-null buffer is copied into a `DataBufferHeap`, installed in the `DataExtractor`, and the data byte order is set; otherwise the extractor is cleared.

## Dependencies
The file depends on `lldb/Core/Opcode.h`, `DataBufferHeap`, `DataExtractor`, LLDB endian utilities, `Stream`, and LLDB forwarding types. It uses LLVM `byteswap` through included endian support and C integer format macros for 64-bit output.

## Integration Points
Disassembly and instruction-emulation code consume `Opcode::Dump` for textual instruction bytes and `Opcode::GetData` for binary extraction. `DataExtractor` integration makes opcode bytes available to readers that expect LLDB's byte-order-aware data abstraction. Stream output integrates with LLDB command and diagnostic formatting.

## Risks
- `eType64` endian-swapping writes through a `uint32_t *` cast while swapping a 64-bit value, which is suspicious and worth regression coverage.
- `eType16_32Tuples` formatting assumes even or word-aligned lengths; odd lengths would index beyond valid pairs.
- Local `swap_buf` is only 8 bytes, so correctness relies on `GetByteSize` for handled swapped types not exceeding that.
- Raw byte and tuple types may return invalid byte order unless explicitly set, which downstream consumers must tolerate.
- Reinterpret casts into `swap_buf` can raise alignment or strict-aliasing concerns on some platforms.

## Test/Build Signals
Compilation validates enum coverage and data-buffer/data-extractor APIs. Tests should cover dump formatting for every opcode type, padding behavior, byte-order defaults, endian-swapped extraction for 16/32/64-bit values, `eType16_2` non-swapped and swapped layouts, tuple formatting for word and halfword lengths, raw byte extraction, and invalid opcode clearing.
