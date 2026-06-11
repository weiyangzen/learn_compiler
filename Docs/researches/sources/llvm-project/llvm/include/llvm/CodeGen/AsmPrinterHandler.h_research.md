# Research: sources/llvm-project/llvm/include/llvm/CodeGen/AsmPrinterHandler.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/AsmPrinterHandler.h`
- Purpose: generic callback interface for auxiliary asm-printer handlers such as debug info and exception handling emitters.
- Important symbols: lifecycle hooks `beginModule`, `endModule`, `beginFunction`, `markFunctionEnd`, `endFunction`, basic-block-section hooks, instruction hooks, funclet hooks; `ExceptionSymbolProvider` typedef.
- Dependencies/integration: `AsmPrinter` owns and drives a vector of these handlers during emission.
- Risks/study notes: handlers may not freely switch sections at every point (`markFunctionEnd` comment is explicit); function/basic-block callback ordering is part of the contract.
