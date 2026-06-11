# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-diamond-template-multiple-vbptrs.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-diamond-template-multiple-vbptrs.cpp`
The 64-bit companion to the previous file, with the same inheritance patterns but 8-byte vbptrs and `i64` memset sizes. It serves the same integration role for `EmitNullBaseClassInitialization`; study note: comparing the two files makes the target-size dependency of vbptr gap calculation explicit.
