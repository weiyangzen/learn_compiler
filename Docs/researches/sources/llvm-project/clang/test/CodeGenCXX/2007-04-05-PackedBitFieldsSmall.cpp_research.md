# Research: sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsSmall.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsSmall.cpp`
Edge case where a packed struct is smaller than the nominal bitfield base type (`unsigned long long X:50; unsigned Y:2`). `testM_Packed` and `testM_Packed2` probe extraction of both fields from undersized storage.
