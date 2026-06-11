# Research: sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-StructPackedFieldUnpacked.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-StructPackedFieldUnpacked.cpp`
Regression for a packed outer struct containing a naturally aligned inner struct `UnPacked`. Accessing `x.B.Y` checks that packed outer layout does not corrupt inner-field addressing.
