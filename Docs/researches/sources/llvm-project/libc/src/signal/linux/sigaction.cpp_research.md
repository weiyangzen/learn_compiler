# Research: sources/llvm-project/libc/src/signal/linux/sigaction.cpp

## Purpose
Implements sigaction by delegating Linux ABI conversion and validation to checked_sigaction.

## Important APIs/Data Structures
Public API is int sigaction(int signal, const struct sigaction *libc_new, struct sigaction *libc_old).

## Control Flow
Calls checked_sigaction. Success returns the helper value; failure sets libc_errno from ErrorOr and returns -1.

## Dependencies
Includes "src/signal/sigaction.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h".

## Integration Points
This is the exported POSIX entrypoint over signal_utils' KernelSigaction and rt_sigaction syscall adapter.

## Risks
The helper owns signal-number validation and SIGABRT serialization; bypassing it would risk ABI or fork/signal races.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
