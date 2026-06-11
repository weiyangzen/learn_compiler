# Research: sources/llvm-project/llvm/lib/Support/DataExtractor.cpp

Source group: `group-006386-663f1cbf0b47`
Grouped report: `Docs/researches/groups/group-006386-663f1cbf0b47_research.md`

## `sources/llvm-project/llvm/lib/Support/DataExtractor.cpp`
- Purpose: bounded, endian-aware binary reader for integers, strings, byte spans, and LEB128.
- Important symbols/config: `prepareRead`, templated `getU/getUs`, scalar getters (`getU8/U16/U24/U32/U64`), `getUnsigned`, `getSigned`, `getCStrRef`, `getBytes`, `getULEB128/getSLEB128`, `Cursor`.
- Dependencies: `LEB128.h`, `SwapByteOrder.h`, `Error`/`Errc`, `StringExtras`.
- Integration role: core utility for parsing object-file/debug-info/binary metadata blobs without repeated manual bounds checks.
- Risks: API mixes raw `uint64_t *offset_ptr` and stateful `Cursor`; many methods silently short-circuit if an `Error` is already set; `getSigned` only supports fixed sizes 1/2/4/8 and otherwise `llvm_unreachable`.
- Study notes: `prepareRead` distinguishes “past end” vs “offset beyond end” errors; `getUnsigned` has a generic path for odd byte widths.
