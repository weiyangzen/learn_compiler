# Research: sources/llvm-project/llvm/lib/MC/MCDisassembler/MCDisassembler.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/MCDisassembler.cpp`
This file provides default `MCDisassembler` behavior: destructor, no-op `onSymbolStart`, default `suggestBytesToSkip()` of 1 byte, and symbolizer plumbing via `tryAddingSymbolicOperand`, `tryAddingPcLoadReferenceComment`, and `setSymbolizer`. It also defines XCOFF-specific symbol ordering through `getSMCPriority` and `XCOFFSymbolInfoTy::operator<`, preferring labels and certain storage mapping classes when multiple symbols share an address. Integration role is “base policy plus XCOFF tiebreaking”; study the comment-stream assertion paths and the hardcoded XCOFF priority table if debugging symbolized disassembly output.
