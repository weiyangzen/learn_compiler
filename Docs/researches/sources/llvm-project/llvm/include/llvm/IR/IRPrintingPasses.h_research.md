# Research: sources/llvm-project/llvm/include/llvm/IR/IRPrintingPasses.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IRPrintingPasses.h`
- Purpose: declares legacy-pass constructors for printing LLVM IR and related helpers.
- Important symbols/configuration: `createPrintModulePass`, `createPrintFunctionPass`, `printLLVMNameWithoutPrefix`, and `isIRPrintingPass`. `createPrintModulePass` has a `ShouldPreserveUseListOrder` toggle, which matters for deterministic/stable textual output.
- Dependencies: uses `raw_ostream`, legacy `ModulePass`/`FunctionPass`/`Pass`, and `StringRef`.
- Integration role: plugs into old pass-manager pipelines for debugging, IR dumps, tests, and tooling that need textual IR emission at module or per-function granularity.
- Risks: this is legacy-pass-manager facing API, so users in new PM code need adapters elsewhere. Printing with or without preserved use-list order can affect textual diffs and test stability.
- Study notes: this header is intentionally thin; the value is mostly in knowing these pass factories exist and that name-printing can be done without `%`/`@`-style prefixes.
