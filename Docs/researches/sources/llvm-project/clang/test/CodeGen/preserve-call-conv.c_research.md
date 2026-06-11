# Research: sources/llvm-project/clang/test/CodeGen/preserve-call-conv.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/preserve-call-conv.c`
Purpose: checks source-level `preserve_most`, `preserve_all`, and `preserve_none` map to the correct LLVM calling conventions on supported targets. Important symbols are `foo`, `boo`, `bar`; dependencies are x86_64/arm64 Linux and Windows targets. Integration role: ABI-attribute lowering test for specialized calling conventions; risk is target-support differences, especially `preserve_none`.
