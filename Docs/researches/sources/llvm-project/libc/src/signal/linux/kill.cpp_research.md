# Research: sources/llvm-project/libc/src/signal/linux/kill.cpp

## Purpose
Implements libc kill by issuing SYS_kill and translating Linux negative errno-style returns into POSIX -1 plus libc_errno.

## Important APIs/Data Structures
Calls syscall_impl<int>(SYS_kill, pid, sig); public API is int kill(pid_t pid, int sig).

## Control Flow
A raw syscall is made. Nonzero return sets libc_errno to the absolute error and returns -1; zero returns success.

## Dependencies
Includes "src/signal/kill.h", "src/__support/OSUtil/syscall.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h", <signal.h>, <sys/syscall.h>.

## Integration Points
Integrates the public signal kill entrypoint with the Linux process signal syscall.

## Risks
Return normalization is important because Linux syscall wrappers may return negative errno values; positive unexpected errors are also normalized.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
