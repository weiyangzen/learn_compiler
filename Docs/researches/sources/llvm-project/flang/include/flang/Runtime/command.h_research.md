# Research: sources/llvm-project/flang/include/flang/Runtime/command.h

## Purpose
Declares runtime entry points for command-line, process, environment, working-directory, hostname, environment mutation, and file unlink operations exposed to Fortran intrinsics/extensions.

## Important APIs/Data Structures
- `ArgumentCount` for `COMMAND_ARGUMENT_COUNT`.
- `GetPID`, with `pid_t` normalized for Windows and POSIX.
- `GetCommand`, `GetCommandArgument`, and `GetEnvVariable` using optional `Descriptor` arguments for values, lengths, and error messages.
- `GetCwd`, `Hostnm`, `PutEnv`, and `Unlink`.

## Control Flow
Lowering calls the relevant function with descriptors for optional outputs when present. The runtime fills character/integer descriptors and returns standard status codes where applicable. OS wrappers perform the underlying process/environment operation.

## Dependencies
Includes `entry-names.h`, `<cstdint>`, and either Windows-specific `pid_t` typedef or `sys/types.h`.

## Integration Points
Connected to Fortran intrinsics `COMMAND_ARGUMENT_COUNT`, `GET_COMMAND`, `GET_COMMAND_ARGUMENT`, and `GET_ENVIRONMENT_VARIABLE`, plus system extension helpers for process and filesystem operations.

## Risks
Status-code behavior must match standard requirements, especially value-too-short and missing-variable cases. Platform type differences for `pid_t` and environment APIs can affect portability. Descriptor lengths and trimming of environment variable names must be handled exactly.

## Test/Build Signals
Tests should exercise optional argument combinations, too-short character outputs, missing arguments/environment variables, `trim_name` behavior, and platform-specific build paths. Integration tests should confirm status constants from `magic-numbers.h` are observed.
