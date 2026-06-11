# Research: sources/llvm-project/llvm/include/llvm/CodeGen/AsmPrinter.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/AsmPrinter.h`
- Purpose: major base class for target asm emission, debug/EH emission coordination, symbol lowering, and many object-format specific output helpers.
- Important symbols: pervasive mutable state for current module/function (`TM`, `OutStreamer`, `MF`, `MMI`, `DD`, current symbols, handlers, section maps); high-level pass hooks (`doInitialization`, `runOnMachineFunction`, `doFinalization`, `SetupMachineFunction`, `emitFunctionBody`); numerous emission helpers for functions, globals, debug info, jump tables, XRay, CFI, inline asm.
- Dependencies/integration: central integration point across codegen, MC layer, DWARF/CodeView, GC metadata, pseudo probes, profile info, and target-specific overrides.
- Risks/study notes: this header is heavily order- and state-driven; many APIs assume current-function context is initialized; subclass hooks are extensive, so behavioral understanding requires tracking which methods a target overrides and when handlers are invoked.
