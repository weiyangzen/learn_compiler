# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-darwin.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-darwin.c`
Purpose: Large ABI conformance suite for i386 Darwin argument passing, returning, varargs, vectors, structs/unions, bitfields, blocks, and alignment edge cases. Important symbols/config: dozens of `f0`-`f67` cases covering scalars, small/large structs, vector wrappers, `sret`, `byval`, enums, block pointers, aligned/packed records, varargs extraction, and special cases like zero-width bitfields. Dependencies/integration: target `i386-apple-darwin9`, `-fblocks`; checks LLVM signature shapes rather than code bodies. Risks/study notes: this is a dense ABI oracle; comments explicitly record known Clang misalignment quirks on i386 for some byval cases.
