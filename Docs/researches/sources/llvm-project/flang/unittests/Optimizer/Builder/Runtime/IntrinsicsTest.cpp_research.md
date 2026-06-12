# Research: sources/llvm-project/flang/unittests/Optimizer/Builder/Runtime/IntrinsicsTest.cpp

## Purpose
This GoogleTest checks runtime-call generation for small system intrinsic wrappers that return group and user identifiers.

## Important APIs/Data Structures
- `fir::runtime::genGetGID()` emits `_FortranAGetGID`.
- `fir::runtime::genGetUID()` emits `_FortranAGetUID`.
- `RuntimeCallTest` supplies the FIR builder and assertion helpers.
- `checkCallOp()` verifies direct result-defining `fir.call` operations.

## Control Flow
Each test invokes one generator with the fixture builder and location, retrieves the defining operation of the returned value, and checks the expected runtime symbol with zero semantic arguments and no added location arguments.

## Dependencies
The file includes `Runtime/Intrinsics.h`, `RuntimeCallTestBase.h`, and GoogleTest.

## Integration Points
These builders support lowering of POSIX-like Fortran intrinsics or extensions that query process identity through the runtime layer.

## Risks
The tests are minimal and do not verify result type beyond the call operation shape. Runtime availability and platform behavior are outside the unit-test scope.

## Test/Build Signals
Built into `FlangOptimizerTests`. Passing confirms the two intrinsic wrappers emit the expected runtime call names.
