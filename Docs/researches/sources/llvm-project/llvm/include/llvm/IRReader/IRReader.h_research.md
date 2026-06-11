# Research: sources/llvm-project/llvm/include/llvm/IRReader/IRReader.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IRReader/IRReader.h`
- Purpose: front-door APIs for loading LLVM IR, auto-detecting bitcode vs textual assembly.
- Important symbols: `getLazyIRModule`, `getLazyIRFileModule`, `parseIR`, `parseIRFile`; optional `ShouldLazyLoadMetadata`, `ParserCallbacks`, `AsmParserContext *`.
- Dependencies/integration: bridges `MemoryBuffer`/filenames, bitcode reader, and asm parser; lazy-loading variants take ownership of buffers or open files and defer function-body deserialization.
- Risks/study notes: lazy and eager parse paths have different semantics/performance; `parseIR` permits parser callbacks and parser-context capture, which is relevant for tooling that needs source-location or data-layout override behavior.
