# Research: sources/llvm-project/libc/src/spawn/linux/posix_spawn.cpp

## Purpose
Implements Linux posix_spawn by forking, replaying optional file actions in the child, and execve-ing the requested path.

## Important APIs/Data Structures
Important helpers are anonymous fork, open, close, dup2, exit, and child_process. It consumes BaseSpawnFileAction, SpawnFileOpenAction, SpawnFileCloseAction, and SpawnFileDup2Action.

## Control Flow
posix_spawn calls fork under SigAbortGuard. The child walks file_actions->__front, dispatches OPEN/CLOSE/DUP2 actions, exits with 127 on setup failure, then calls SYS_execve. The parent returns a child pid through pid when requested or returns a positive errno value if fork failed.

## Dependencies
Includes "src/spawn/posix_spawn.h", "src/__support/CPP/optional.h", "src/__support/OSUtil/syscall.h", "src/__support/common.h", "src/__support/macros/config.h", "src/spawn/file_actions.h", "hdr/fcntl_macros.h", "hdr/types/mode_t.h", "src/signal/linux/signal_utils.h", <signal.h>, <spawn.h>, <sys/syscall.h> and uses syscall_impl, cpp::optional, fcntl macros, mode_t, signal_utils, spawn.h, and Linux syscall numbers.

## Integration Points
This file is the consumer of the generic file_actions list built by addopen/addclose/adddup2. It integrates with signal_utils to block signals during fork and with the kernel through fork/clone/open/openat/dup2/dup3/close/execve/exit syscalls.

## Risks
Current TODOs are significant: attr is unused, child setup errors are not reported to the parent, and success is returned before confirming exec startup. File action path pointers are not copied.

## Test/Build Signals
The Linux CMake target declares syscall, optional, file_actions, and signal_utils dependencies. Runtime tests should cover action ordering, fork failure, exec failure, and action failure behavior.
