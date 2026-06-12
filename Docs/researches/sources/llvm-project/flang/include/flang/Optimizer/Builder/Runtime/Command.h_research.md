# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Command.h

## Purpose
`Runtime/Command.h` declares builder helpers for command-line, environment, process ID, current directory, host name, environment mutation, perror, and unlink runtime calls. These implement Fortran intrinsics and GNU extensions related to the process environment.

## Important APIs/Data Structures
APIs include `genCommandArgumentCount`, `genGetCommand`, `genGetPID`, `genGetCommandArgument`, `genGetEnvVariable`, `genGetCwd`, `genHostnm`, `genPerror`, `genPutEnv`, and `genUnlink`. Many arguments are `fir.box` values that may represent absent optional arguments but must still be non-null MLIR values.

## Control Flow
Intrinsic lowering prepares required scalar or boxed arguments, creates absent boxes for omitted optional outputs, and calls the appropriate helper. Status values are returned from routines such as GET_COMMAND, GET_COMMAND_ARGUMENT, GET_ENVIRONMENT_VARIABLE, GETCWD, HOSTNM, PUTENV, and UNLINK.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. It depends conceptually on runtime command/environment APIs and FIR boxing conventions.

## Integration Points
`IntrinsicCall.h` dispatches process/environment intrinsics to these helpers. They also tie into character runtime lowering because many arguments are character buffers and result/status boxes.

## Risks
Optional arguments must be represented as absent boxes rather than missing MLIR values where documented. Character length and buffer descriptors must match runtime expectations. Platform behavior for process/environment calls can vary.

## Test/Build Signals
Tests should verify runtime calls for GET_COMMAND, GET_COMMAND_ARGUMENT, GET_ENVIRONMENT_VARIABLE, GETPID, GETCWD, HOSTNM, PUTENV, PERROR, and UNLINK, including omitted optional arguments. Runtime tests should check status and length behavior.
