# Research: sources/llvm-project/clang/test/CodeGen/avoidTBAAonASMstore.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/avoidTBAAonASMstore.cpp`
Purpose: ensures a store caused by MS-style inline asm output does not get TBAA metadata. The only function is `foo`, built for 32-bit x86 with `-fasm-blocks`. Integration is metadata hygiene around opaque asm side effects; low complexity but important for alias-analysis correctness.
