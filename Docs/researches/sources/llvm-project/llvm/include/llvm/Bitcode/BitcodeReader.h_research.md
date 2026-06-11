# Research: sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeReader.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/Bitcode/BitcodeReader.h`
- Purpose: public interface for parsing LLVM bitcode modules, summaries, and metadata, including lazy materialization and compatibility helpers.
- Key symbols: callback typedefs for data layout/type inspection, `ParserCallbacks`, `BitcodeLTOInfo`, `BitcodeModule`, `BitcodeFileContents`, free functions for parsing/listing/summarizing bitcode, magic checks, wrapper skipping, and `BitcodeError`.
- Integration/risk/study: bridges new `Expected/Error` APIs to legacy `ErrorOr` clients; `BitcodeModule` stores buffer slices/bit offsets rather than parsed state, enabling deferred parsing; wrapper/raw magic helpers and `SkipBitcodeWrapperHeader` are low-level ABI gates.
