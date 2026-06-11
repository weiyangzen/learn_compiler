# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPack.def

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MsgPack.def`
- Purpose: X-macro source for MessagePack format constants, split by semantic class: fixed first-byte tags, fix-bit prefixes/masks, fix-size maxima, fixed ext lengths, and negative fixint minimum.
- Key content: exact opcode bytes for scalar/container tags and the bit patterns that identify fixmap/fixarray/fixstr/fixint encodings.
- Integration/risk/study: intended for multiple expansions from `MsgPack.h`; the header guard requires at least one `HANDLE_MP_*` macro, so include order and macro hygiene matter.
