# Research: sources/llvm-project/flang/include/flang/Frontend/ParserActions.h

## Purpose
This header declares helper functions used by frontend actions to operate on parser, cooked source, parse tree, provenance, pre-FIR tree, and lowering bridge state.

## Important APIs/Data Structures
The API includes `getAllCooked`, `parseAndLowerTree`, `dumpTree`, `dumpProvenance`, `dumpPreFIRTree`, `formatOrDumpPrescanner`, `debugMeasureParseTree`, `debugUnparseNoSema`, `debugUnparseWithSymbols`, `debugUnparseWithModules`, and `debugDumpParsingLog`.

## Control Flow
Frontend actions call these helpers after their prerequisite phase has been established. Prescan actions format or dump preprocessed/cooked output; parse actions dump or unparse parse trees; semantic actions unparse with symbols/modules or lower through `LoweringBridge`.

## Dependencies
The header forward-declares LLVM streams/string refs, Flang parser `Parsing`/`AllCookedSources`, lowering `LoweringBridge`, and PFT program types. It depends only on `<string>` directly.

## Integration Points
`FrontendActions.h` subclasses use these functions to implement debug and lowering actions. `parseAndLowerTree` is the point where frontend parser state is handed to lowering.

## Risks
The helpers assume `CompilerInstance` has the necessary parser/cooked/semantic state for the requested operation. Calling a debug helper before the right phase can trigger assertions or incomplete output.

## Test/Build Signals
Tests should verify each debug action emits expected tree/provenance/unparse/log output and that `parseAndLowerTree` is invoked only after successful parse/sema setup.
