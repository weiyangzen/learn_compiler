# Research: sources/llvm-project/bolt/include/bolt/Passes/AsmDump.h

## Purpose
`AsmDump.h` declares a pass that dumps `BinaryFunction` state as assembly, including CFG, profile data, jump tables, and CFI state. It is an analysis/debugging output pass rather than an optimization.

## Important APIs and Data Structures
`AsmDumpPass` derives from `BinaryFunctionPass`. It disables normal pass printing through its constructor and `shouldPrint` override, returns the name `asm-dump`, and implements `runOnFunctions`.

## Control Flow
The pass entry point receives `BinaryContext` and emits assembly-form dumps for functions according to implementation-defined output behavior. It does not request per-function debug printing from the generic pass manager path.

## Dependencies
The header depends on `BinaryPasses.h` for pass infrastructure and binary context/function types.

## Integration Points
The pass is used by debugging, testing, and user-facing dump options. It integrates with `BinaryFunction` assembly printing and must observe annotations, jump tables, profile counts, and CFI state before lower/clean passes remove or convert metadata.

## Risks
Because this pass is for inspection, the main risk is stale or misleading output if it runs after metadata has been lowered or stripped. It should avoid mutating function state. Suppressing `shouldPrint` avoids duplicate generic dumps but means all intended output must be in `runOnFunctions`.

## Test and Build Signals
Signals include assembly dump tests and checks for CFG/profile/jump-table/CFI rendering. Build risks are tied to pass-base changes or `BinaryFunction` printing API changes.
