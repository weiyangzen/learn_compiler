# Research: sources/llvm-project/llvm/lib/MC/MCDisassembler/Disassembler.h

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/Disassembler.h`
`LLVMDisasmContext` is the C API-facing state bundle created by `LLVMCreateDisasm()` and reused for per-instruction decoding/printing. It owns target MC components (`MCAsmInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstrInfo`, `MCContext`, `MCDisassembler`, `MCInstPrinter`) plus caller callbacks (`LLVMOpInfoCallback`, `LLVMSymbolLookupCallback`), disassembly options, CPU string, and a comment buffer/stream for symbolizer output. Integration-wise this is the bridge between the C disassembler API and target-specific MC machinery; the notable risk is lifetime/ownership sensitivity, especially the raw `const Target *` with the FIXME about `unique_ptr` causing deletion issues.
