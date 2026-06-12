# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/StopTest.cpp

## Purpose
This GoogleTest validates runtime-call generation for program exit handling.

## Important APIs/Data Structures
- `fir::runtime::genExit()` emits the runtime exit call.
- `RuntimeCallTest` provides builder, integer type, and module/function block.
- `checkBlockForCallOp()` scans the insertion block for the expected call.

## Control Flow
The test creates an `i32` status constant, calls `genExit()`, obtains the current function entry block from the fixture, and verifies that `_FortranAExit` appears with one argument.

## Dependencies
The file includes `Runtime/Stop.h`, `RuntimeCallTestBase.h`, and GoogleTest.

## Integration Points
Exit generation is used by lowering for `STOP`, `ERROR STOP`, or related termination paths after frontend/lowering decisions choose the runtime operation.

## Risks
The test only checks the generic exit call, not full STOP-code formatting, quiet/error-stop behavior, or process termination semantics. It assumes the call is inserted into the existing fixture block.

## Test/Build Signals
Built into `FlangOptimizerTests`. Passing indicates the stop/exit runtime builder emits `_FortranAExit` in the expected block.
