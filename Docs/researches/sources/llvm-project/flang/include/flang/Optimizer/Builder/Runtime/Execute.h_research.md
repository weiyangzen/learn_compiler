# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Execute.h

## Purpose
`Runtime/Execute.h` declares the builder helper for the `EXECUTE_COMMAND_LINE` intrinsic runtime call. It packages command execution arguments and optional result outputs for the Fortran runtime.

## Important APIs/Data Structures
The sole API is `genExecuteCommandLine`, taking command, wait, exit status, command status, and command message MLIR values. The comments specify that `wait` is a bool that can be absent, while `exitstat`, `cmdstat`, and `cmdmsg` are absent-capable boxes.

## Control Flow
Intrinsic lowering prepares the command expression and optional arguments, materializes absent placeholders where needed, and emits this runtime call. The runtime handles command execution and updates boxed outputs.

## Dependencies
The header forward declares `mlir::Value`, `mlir::Location`, and `fir::FirOpBuilder`. It follows the same runtime-call builder style as `Command.h`.

## Integration Points
This helper is called from intrinsic/subroutine lowering for `EXECUTE_COMMAND_LINE`. It integrates with character boxing for the command and command message and optional argument lowering.

## Risks
Optional arguments must be represented according to runtime expectations. The command string descriptor and wait flag must have compatible types. Platform shell behavior is outside lowering control but affects runtime tests.

## Test/Build Signals
Tests should inspect lowering for `EXECUTE_COMMAND_LINE` with all optional combinations. Runtime tests should validate status and message updates for successful and failing commands.
