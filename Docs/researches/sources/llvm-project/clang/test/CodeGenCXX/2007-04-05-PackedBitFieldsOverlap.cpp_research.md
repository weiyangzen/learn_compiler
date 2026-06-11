# Research: sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsOverlap.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsOverlap.cpp`
Packed-struct regression where a bitfield cluster is followed by `char c`, forcing nontrivial overlap/alignment decisions. The test function reads `i_Packed`; integration role is precise layout math.
