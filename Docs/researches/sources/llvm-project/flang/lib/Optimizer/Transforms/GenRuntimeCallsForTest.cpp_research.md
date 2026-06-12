# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/GenRuntimeCallsForTest.cpp

## Purpose
`GenRuntimeCallsForTest.cpp` is a developer/testing pass that materializes declarations, and optionally wrapper calls, for runtime functions listed in `RuntimeFunctions.inc`. It exists to exercise Flang runtime function builders rather than to optimize user programs.

## Important APIs/Data Structures
- `GenRuntimeCallsForTestPass` is the generated module pass.
- `KNOWN_IO_FUNC` and `KNOWN_RUNTIME_FUNC` macros expand entries from `RuntimeFunctions.inc` into `func.func` declarations via runtime builder helpers.
- `testPrefix` is `"test_"` and prefixes generated wrapper functions.
- The `doGenerateCalls` option controls whether only declarations or declarations plus wrappers are emitted.

## Control Flow
The pass creates a FIR builder for the module, then includes `RuntimeFunctions.inc` to populate an array of known runtime function declarations. If wrapper generation is disabled, it stops after ensuring declarations exist. If enabled, it creates one public wrapper per runtime function with the same function type, adds an entry block, forwards all arguments into a `fir.call` of the runtime declaration, returns the call results, and moves wrappers to the beginning of the module.

## Dependencies
The file depends on FIR runtime builder APIs, I/O and general runtime entry name macros, FIR call/support ops, MLIR LLVM attributes, and the generated `RuntimeFunctions.inc` table.

## Integration Points
This pass is intended for lit/developer tests that need all runtime declarations and call signatures generated from the canonical runtime table. It validates the runtime builder table and creates predictable wrapper names for inspection.

## Risks
It is not a production optimization pass; running it in normal pipelines would add many test wrappers. The wrapper insertion order is manually adjusted, so tests may rely on module order. Correctness depends entirely on `RuntimeFunctions.inc` and runtime builder signatures.

## Test/Build Signals
The primary signal is generated FIR showing private runtime declarations and public `test_<runtime>` wrappers that call and return correctly for functions with and without results. Build coverage should ensure all table entries compile when included through these macros.
