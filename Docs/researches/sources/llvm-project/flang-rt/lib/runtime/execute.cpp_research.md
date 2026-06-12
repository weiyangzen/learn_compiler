# Research: sources/llvm-project/flang-rt/lib/runtime/execute.cpp

## Purpose
Implements the Fortran `EXECUTE_COMMAND_LINE` intrinsic, including synchronous execution, asynchronous best-effort execution, `EXITSTAT`, `CMDSTAT`, and `CMDMSG` handling.

## Important APIs/Data Structures
The main exported function is `RTNAME(ExecuteCommandLine)`. Helper routines include `CheckAndCopyCharsToDescriptor`, `CheckAndStoreIntToDescriptor`, and `TerminationCheck`. The internal `CMD_STAT` enum maps standard-defined and processor-dependent command status values.

## Control Flow
The command descriptor is null-terminated, optional descriptors are validated, and `CMDSTAT` is initialized to success. Synchronous execution uses `std::system`, then `TerminationCheck` decodes errno, Windows status 9009, POSIX signal/stopped/exited status, shell 126/127, and unexpected cases. Asynchronous execution uses Windows `CreateProcessW` or POSIX fork/session/exec handling and records unsupported or failure states in `CMDSTAT`.

## Dependencies
Uses descriptor helpers, environment/stat utilities, `Terminator`, allocation helpers, `<future>`, libc process APIs, Windows process APIs, and POSIX signal/wait/unistd APIs.

## Integration Points
The frontend lowers `EXECUTE_COMMAND_LINE` to this runtime entry. Descriptor copying connects Fortran character/integer optional arguments to C process status.

## Risks
Shell status interpretation is platform-specific. Asynchronous semantics differ by OS, and command string conversion on Windows can fail. Missing `CMDSTAT` turns many failures into runtime termination.

## Test/Build Signals
Tests should cover successful commands, missing commands, nonzero exit statuses, no `CMDSTAT` error termination, descriptor padding of `CMDMSG`, `WAIT=.false.`, and Windows/POSIX conditional behavior.
