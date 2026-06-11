# Research: sources/llvm-project/clang/test/CodeGen/tbaa-struct.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct.cpp`
Purpose: comprehensive copy-metadata test for structs, unions, bitfields, zero-width bitfields, and `may_alias` typedefs. `copy`–`copy12` all become `llvm.memcpy`, with old mode expecting `!tbaa.struct` and new mode often expecting a whole-object `!tbaa` plus, for bitfields, retained `!tbaa.struct`. Risk is incorrect copy granularity or loss of special union/bitfield handling.
