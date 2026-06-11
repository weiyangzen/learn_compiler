# Research: sources/llvm-project/llvm/lib/MC/MCDisassembler/Disassembler.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDisassembler/Disassembler.cpp`
- Purpose: implements the public C disassembler API (`LLVMCreateDisasm*`, `LLVMDisasmInstruction`, `LLVMSetDisasmOptions`, `LLVMDisasmDispose`). It builds the full MC disassembly stack from a triple/CPU/features and prints one decoded instruction at a time.
- Dependencies/integration: wires together `TargetRegistry`, `MCRegisterInfo`, `MCAsmInfo`, `MCInstrInfo`, `MCSubtargetInfo`, `MCContext`, `MCDisassembler`, `MCRelocationInfo`, `MCSymbolizer`, and `MCInstPrinter`. Option handlers mutate printer/context behavior for markup, hex immediates, comments, alt syntax, latency, and color.
- Risks/study notes: `SoftFail` is treated the same as `Fail` and returns 0 bytes; callers must decide fallback stepping. Comment emission assumes newline-terminated entries, and asm-printer variant switching simply toggles between dialect `0` and `1`, so targets with more complex variant models are not represented here.
