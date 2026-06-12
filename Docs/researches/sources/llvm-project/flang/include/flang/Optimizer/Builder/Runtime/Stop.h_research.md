# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Stop.h

## Purpose
`Runtime/Stop.h` declares builder helpers for terminating or aborting a Fortran program and for reporting fatal user errors detected at runtime.

## Important APIs/Data Structures
The APIs are `genExit`, `genAbort`, and `genReportFatalUserError`. `genExit` accepts a status value, `genAbort` emits an abort call, and `genReportFatalUserError` accepts an LLVM string reference message.

## Control Flow
Lowering for `EXIT`, `ABORT`, STOP-like paths, or runtime validation failures calls these helpers at the point where control should terminate or report a fatal condition. The helper emits the appropriate runtime call and any message materialization needed.

## Dependencies
The header forward declares `llvm::StringRef`, MLIR value/location, and `fir::FirOpBuilder`. It depends on Fortran runtime termination routines.

## Integration Points
This API is used by intrinsic lowering and by generated runtime checks in lowering/optimization paths. It also supports TODO/error paths that must become runtime user errors rather than compiler crashes.

## Risks
Termination calls must be emitted in control-flow-valid locations. Status value type must match runtime expectations. Fatal messages should be stable and not depend on temporary storage that disappears before the call.

## Test/Build Signals
Tests should inspect emitted runtime calls for EXIT, ABORT, and generated fatal checks. Runtime tests can verify exit status and diagnostic behavior where practical.
