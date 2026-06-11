# Research: sources/llvm-project/llvm/lib/BinaryFormat/MsgPackReader.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackReader.cpp`
- Purpose: low-level streaming MessagePack decoder producing `msgpack::Object`.
- Important symbols: constructors from `MemoryBufferRef`/`StringRef`, `Reader::read`, templated helpers `readRaw`, `readInt`, `readUInt`, `readLength`, `readExt`, and raw/ext constructors `createRaw`, `createExt`.
- Dependencies: `MsgPack.h`, endian helpers, LLVM `Expected`/`StringError`.
- Integration role: binary parser underpinning the higher-level MsgPack document reader.
- Risks: error strings are coarse and some wording is reused inaccurately (`readUInt` reports `"Invalid Int..."`); reader exposes raw `StringRef`/payload slices into the input buffer, so caller must manage lifetime; unsupported first bytes produce hard failure.
- Study notes: fixint/fixstr/fixarray/fixmap handling is done via bit masks after the explicit opcode switch, matching MsgPack wire layout.
