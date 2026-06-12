# Research: sources/llvm-project/flang/include/flang/Runtime/execute.h

## Purpose
Declares the runtime entry point for the Fortran `EXECUTE_COMMAND_LINE` intrinsic subroutine.

## Important APIs/Data Structures
- `ExecuteCommandLine(const Descriptor &command, bool wait, const Descriptor *exitstat, const Descriptor *cmdstat, const Descriptor *cmdmsg, const char *sourceFile, int line)`.
- `Descriptor` carries the command string and optional output arguments.

## Control Flow
Lowering passes the command descriptor, wait flag, and optional descriptors for exit status, command status, and command message. The runtime executes the command synchronously or asynchronously according to `wait` and fills optional outputs.

## Dependencies
Includes `entry-names.h` and forward-declares `Descriptor`.

## Integration Points
Used directly for Fortran `EXECUTE_COMMAND_LINE`. It integrates with command/status constants and runtime diagnostics via source file and line.

## Risks
Behavior is OS-dependent, especially asynchronous execution, shell invocation, exit status encoding, and command message content. Optional descriptors must be valid and correctly typed when present.

## Test/Build Signals
Tests should cover `WAIT=.TRUE.`, `WAIT=.FALSE.`, success and failure commands, absent optional outputs, too-short command message buffers, and source-location diagnostics. Platform build coverage is important.
