# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-alignment-fail.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-alignment-fail.cpp`
Windows MS ABI layout regression test for a class `A : virtual B` with RTTI disabled, confirming 32-bit uses a packed layout `<{ ptr, %struct.B }>` while 64-bit does not. It documents that Microsoft virtual-base layout needs packed pointer placement on 32-bit; risk is target-specific record layout breakage.
