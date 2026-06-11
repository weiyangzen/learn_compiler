# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-inline-asm-prefix.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-inline-asm-prefix.c`
Purpose: checks Microsoft-style inline asm parser preserves instruction encoding prefixes `vex`, `vex2`, `vex3`, and `evex` in emitted IR asm strings. Important configuration is `-fasm-blocks`, Windows MSVC triple, AVX/AVX512 features, and both Intel/AT&T backend syntax selections. Integration role: ensures prefix tokens survive frontend parsing irrespective of LLVM asm syntax mode because the asm block is emitted as `inteldialect`. Risk/study note: this is a parser/pretty-print regression test, not an execution semantics test.
