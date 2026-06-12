# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/RuntimeCallTestBase.h

## Purpose
This header defines the shared GoogleTest fixture and assertion helpers used by Flang optimizer runtime-call generation tests.

## Important APIs/Data Structures
- `RuntimeCallTest : public testing::Test` initializes MLIR/FIR state for runtime builder tests.
- Fixture members include `mlir::MLIRContext`, `mlir::ModuleOp`, `fir::KindMapping`, `fir::FirOpBuilder`, and common scalar/box/character/logical types.
- `checkCallOp()` verifies a `fir::CallOp` callee name and argument count, optionally accounting for source location arguments.
- `checkCallOpFromResultBox()` follows uses through optional `fir.convert` operations to locate a call.
- `checkBlockForCallOp()` scans a block for a call by name.

## Control Flow
`SetUp()` loads FIR dialects, creates a module, inserts a dummy function and entry block, initializes `FirOpBuilder`, and caches common type handles. Helper functions are then used by individual test files to inspect generated operations after runtime builder calls.

## Dependencies
The header includes GoogleTest, FIRBuilder, KindMapping, and InitFIR support. It depends on FIR dialect loading and MLIR function/module operations.

## Integration Points
Every runtime builder unit test in this directory depends on the fixture. It standardizes builder setup and call-shape validation for compiler/runtime ABI tests.

## Risks
The helpers assume runtime calls are represented as `fir::CallOp` and that location arguments are usually appended. Changes to call lowering representation, location-argument policy, or conversion insertion can affect many tests at once.

## Test/Build Signals
The header itself is not a test target, but successful compilation and passing runtime builder tests signal that the shared fixture and helper assertions match current FIR call representation.
