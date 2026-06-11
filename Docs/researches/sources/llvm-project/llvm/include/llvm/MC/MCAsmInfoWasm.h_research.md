# Research: sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoWasm.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCAsmInfoWasm.h`
Purpose: WebAssembly-specific `MCAsmInfo` subclass. Important symbols: constructor and `printSwitchToSection` override. Dependencies: generic asm info and section-printing machinery. Integration role: textual wasm assembly section switching is specialized here while otherwise reusing the common asm-info framework. Risks/study notes: header is intentionally thin, so substantive wasm policy lives in constructor/implementation.
