# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenACC/Analysis/FIROpenACCSupportAnalysis.h

## Purpose
`FIROpenACCSupportAnalysis.h` declares a FIR-specific implementation object for MLIR OpenACC support analysis. It teaches OpenACC analyses how to reason about FIR values, symbols, diagnostics, and recipe names.

## Important APIs/data structures
The central class is `fir::acc::FIROpenACCSupportAnalysis`. It exposes `getVariableName`, `getRecipeName`, `emitNYI`, `isValidSymbolUse`, and `isValidValueUse`. The API is designed to be installed into `mlir::acc::OpenACCSupport` through `setImplementation`.

## Control flow
Consumers obtain the OpenACC support analysis from a pass and set this FIR implementation. Later OpenACC analysis calls dispatch into these methods when variable naming, recipe naming, diagnostic emission, symbol use, or value use checks encounter FIR constructs.

## Dependencies
The header depends on MLIR OpenACC, operation, region, and value declarations, plus standard strings.

## Integration points
The `acc-initialize-fir-analyses` pass described in OpenACC `Passes.td` is the likely pipeline entry point that installs this analysis. Recipe creation utilities and OpenACC lowering passes rely on the same naming and validity semantics.

## Risks
If this analysis is not installed before OpenACC passes, generic OpenACC logic may mishandle FIR-specific types or symbol ownership. Incorrect validity checks can either reject legal captured values or allow invalid references into outlined/offloaded regions.

## Test/build signals
Build coverage comes from OpenACC analysis/pass implementations. Behavioral tests should cover FIR variable naming, recipe naming for FIR types, symbol references, and value capture validity in OpenACC regions.
