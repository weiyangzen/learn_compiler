# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackReader.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPackReader.h`
- Purpose: streaming MessagePack decoder that reads one object at a time from memory without building a DOM.
- Key symbols: `Type`, `ExtensionType`, `Object` tagged union, and `Reader` with templated helpers for raw/integer/length/ext decoding plus `createRaw`/`createExt`.
- Integration/risk/study: collection reads are shallow headers only, so callers must recursively drain array/map contents; returned `StringRef`/extension bytes alias the input buffer lifetime; error handling is `Expected<bool>` with `false` meaning clean EOF.
