# Research: sources/llvm-project/llvm/lib/IR/IRPrintingPasses.cpp

Source group: `group-006349-846b3683606c`
Grouped report: `Docs/researches/groups/group-006349-846b3683606c_research.md`

## `sources/llvm-project/llvm/lib/IR/IRPrintingPasses.cpp`
- Purpose: legacy pass-manager wrappers for printing modules or functions.
- Important symbols: `PrintModulePassWrapper`, `PrintFunctionPassWrapper`, `createPrintModulePass`, `createPrintFunctionPass`, and `isIRPrintingPass`.
- Dependencies/integration: uses print-list filtering helpers (`isFunctionInPrintList`, `forcePrintModuleIR`), legacy `ModulePass`/`FunctionPass`, and `raw_ostream`.
- Risks: printing behavior changes based on global print-list settings; function printing can emit either the whole module or a function value depending on `forcePrintModuleIR()`.
- Study notes: these are thin utility passes; the interesting behavior is selective printing when the print list is not `*`.
