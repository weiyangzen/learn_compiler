# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-x86asm.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef-x86asm.cpp`
Architecture-specific no-diagnostics test showing typedefs and aliases referenced only from MS-style inline asm still count as used. It depends on x86 registration and `-fasm-blocks`.
