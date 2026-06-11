# Research: sources/llvm-project/clang/test/CodeGenCXX/2009-12-23-MissingSext.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2009-12-23-MissingSext.cpp`
Bug regression ensuring a 24-bit signed bitfield is sign-extended before use when passed by value. `bar(struct foo p, int x)` checks repeated `ashr` extraction rather than reading uninitialized upper bits.
