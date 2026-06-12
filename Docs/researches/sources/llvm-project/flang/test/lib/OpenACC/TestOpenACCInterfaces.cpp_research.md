# Research: sources/llvm-project/flang/test/lib/OpenACC/TestOpenACCInterfaces.cpp

## Purpose
Registers a test pass that inspects OpenACC operation interfaces around FIR/HLFIR data layout and operation behavior.

## Important APIs/Data Structures
Primary type is `TestFIROpenACCInterfaces`, exported through `fir::test::registerTestFIROpenACCInterfacesPass()`. It uses MLIR builders, OpenACC dialect ops, FIR/HLFIR dialects, and Flang data-layout support.

## Control Flow
The pass walks or constructs relevant operations, checks OpenACC interface methods, and emits test-observable output. Registration makes it available to `fir-opt` in test builds.

## Dependencies
Depends on MLIR arith, DLTI, OpenACC dialect, MLIR pass infrastructure, FIRDialect, HLFIRDialect/ops, and Flang data-layout support.

## Integration Points
Integrated through `FIRTestOpenACCInterfaces` and `fir-opt` test-library linkage. OpenACC lit tests use the pass to validate interface contracts independent of full lowering.

## Risks
Risks include dialect interface drift, target data-layout assumptions becoming stale, and test-only output formats changing under FileCheck tests.

## Test/Build Signals
Build signal is the test library linking. Test signal is OpenACC interface lit coverage passing under `fir-opt`.
