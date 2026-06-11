# Research: sources/llvm-project/llvm/lib/BinaryFormat/MsgPackWriter.cpp

Source group: `group-006264-23e55c3ce52b`
Grouped report: `Docs/researches/groups/group-006264-23e55c3ce52b_research.md`

## `sources/llvm-project/llvm/lib/BinaryFormat/MsgPackWriter.cpp`
- Purpose: low-level MessagePack encoder for scalars, strings, binaries, containers, and extensions.
- Important symbols: `Writer::writeNil`, overloads for `bool`, `int64_t`, `uint64_t`, `double`, `StringRef`, `MemoryBufferRef`, plus `writeArraySize`, `writeMapSize`, `writeExt`.
- Dependencies: `MsgPack.h`, endian writer wrapper, `<cmath>`.
- Integration role: serializer used by `Document::writeToBlob` and any other code needing LLVM’s MsgPack emission.
- Risks: float emission chooses `Float32` whenever the value lies in the `float` range, despite the comment claiming “no loss of precision”; compatible mode forbids bin format and changes string opcode selection; oversized payloads assert rather than returning recoverable errors.
- Study notes: integer encoding follows compactest fitting opcode; container size methods choose fix/16/32 encodings by length thresholds.
