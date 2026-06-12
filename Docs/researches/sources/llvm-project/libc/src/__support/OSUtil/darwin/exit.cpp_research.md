# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/exit.cpp

## Purpose
Implements Darwin `internal::exit` using the raw `SYS_exit` syscall.

## Important APIs/Data Structures
The file defines `internal::exit(int status)` and calls `syscall_impl<long>(SYS_exit, status)`.

## Control Flow
The function loops forever issuing `SYS_exit`, satisfying noreturn even if the syscall unexpectedly returns.

## Dependencies
It depends on Darwin `syscall.h`, common support, config macros, and `<sys/syscall.h>`.

## Integration Points
Darwin libc exit paths use this OSUtil implementation.

## Risks
It uses `SYS_exit` rather than a higher-level process-group exit helper. If syscall numbering or ABI differs, exit fails and loops.

## Test/Build Signals
Build tests should verify syscall availability. Runtime tests can use subprocess exit status checks.
