# Research: sources/llvm-project/llvm/include/llvm/Support/DataExtractor.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/DataExtractor.h`
- Purpose: endian-aware binary decoding helper over a caller-owned byte buffer, with both raw-offset and error-sticky cursor APIs.
- Important symbols: `Uint24`, `DataExtractor`, nested `Cursor`, string readers (`getCStrRef`, `getFixedLengthString`, `getBytes`), integer readers (`getUnsigned`, `getU8/U16/U24/U32/U64`, signed variants), LEB128 readers, `skip`, `eof`, offset validation helpers.
- Configuration: extractor stores only `StringRef Data` and `IsLittleEndian`; callers supply sizes and offsets explicitly.
- Dependencies: `StringRef`, `Compiler.h`, `DataTypes.h`, `Error.h`.
- Integration role: core binary-parsing utility for object/debug/attribute parsers; the cursor form reduces repetitive error plumbing in sequential decoders.
- Risks: bounds correctness depends on `prepareRead`; many functions return zero/default on failure, so callers must honor `Error`/`Cursor` state instead of treating returned values alone as authoritative.
- Study notes: the `Cursor` contract is the most important part of this header; it is intentionally sticky and move-only in its error handling via `takeError()`.
