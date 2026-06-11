# Research: sources/llvm-project/llvm/lib/Support/ConvertUTFWrapper.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/ConvertUTFWrapper.cpp`
- Purpose: higher-level C++ wrappers around `ConvertUTF.cpp` for `std::string`, `std::wstring`, `ArrayRef`, BOM handling, and convenience predicates.
- Important symbols/config: `ConvertUTF8toWide`, `ConvertCodePointToUTF8`, `hasUTF16ByteOrderMark`, `convertUTF16ToUTF8String`, `convertUTF32ToUTF8String`, `convertUTF8ToUTF16String`, `convertWideToUTF8`, `IsSingleCodeUnitUTF*Codepoint`.
- Dependencies: `ConvertUTF.h`, `ADT::bit` byteswap helpers, STL strings/vectors.
- Integration role: the practical interface most LLVM code should use instead of raw pointer transcoding primitives.
- Risks: asserts require destination containers be initially empty; reinterpret-cast based buffer handling assumes alignment/representation constraints that are asserted but still delicate; `wstring` behavior is platform-width dependent.
- Study notes: BOM-swapped UTF-16/UTF-32 inputs are byteswapped into temporary vectors; outputs are resized with an extra temporary slot to guarantee null-terminated backing storage.
