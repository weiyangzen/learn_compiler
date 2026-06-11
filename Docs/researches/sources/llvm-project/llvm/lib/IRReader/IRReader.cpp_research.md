# Research: sources/llvm-project/llvm/lib/IRReader/IRReader.cpp

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/IRReader/IRReader.cpp`
- Purpose: provides file/buffer entry points for loading LLVM IR, dispatching between assembly parsing and bitcode parsing, plus a C API wrapper.
- Key symbols: `getLazyIRModule`, `getLazyIRFileModule`, `parseIR`, `parseIRFile`, `LLVMParseIRInContext`, `LLVMParseIRInContext2`; timing constants `TimeIRParsing*` drive `NamedRegionTimer`.
- Dependencies/integration: uses `isBitcode`, `getOwningLazyBitcodeModule`, `parseBitcodeFile`, `parseAssembly`, `MemoryBuffer`, `SMDiagnostic`, and `AsmParserContext`. `ParserCallbacks.DataLayout` is threaded into assembly parsing for caller customization.
- Risks/study notes: errors from bitcode readers are normalized into `SMDiagnostic` text. The C API allocates `OutMessage` with `strdup`, so callers must free it. `parseIRFile` opens input as text but still probes for bitcode first, so the actual format decision stays in `parseIR`.
