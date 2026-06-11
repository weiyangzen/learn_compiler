# Research: sources/llvm-project/llvm/include/llvm/Support/SwapByteOrder.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SwapByteOrder.h`
Purpose: small inline byte-swap API for integers, floats, doubles, enums, and in-place mutation. Important symbols are host-endianness constants `IsBigEndianHost`/`IsLittleEndianHost`, overload set `getSwappedBytes`, and template `swapByteOrder(T&)`. Dependencies are LLVM `byteswap`, `bit_cast`, `to_underlying`, and standard type traits. Integration role: generic endian conversion utility used by binary readers/writers and target support code. Risks/study notes: enum support assumes underlying type is byteswappable; float/double swapping is bit reinterpretation, not numeric conversion.
