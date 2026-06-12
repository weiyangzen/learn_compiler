# Research: sources/llvm-project/libc/src/spawn/posix_spawn_file_actions_addclose.cpp

## Purpose
Implements `posix_spawn_file_actions_addclose`, one of the POSIX spawn file-action management entrypoints.

## Important APIs/Data Structures
Public API is `int posix_spawn_file_actions_addclose(posix_spawn_file_actions_t *__restrict actions, int fd)`; internal data structures come from file_actions.h.

## Control Flow
Validates actions is non-null and fd is non-negative, allocates SpawnFileCloseAction with AllocChecker placement new, appends it to the list, and returns EINVAL, EBADF, ENOMEM, or 0.

## Dependencies
Includes "posix_spawn_file_actions_addclose.h", "file_actions.h", "src/__support/CPP/new.h", "src/__support/alloc-checker.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", <spawn.h>.

## Integration Points
The actions produced here are later interpreted by linux/posix_spawn.cpp in the child process before execve.

## Risks
These functions return error numbers directly rather than setting libc_errno. Allocation failures and invalid fd checks must remain consistent with POSIX spawn expectations.

## Test/Build Signals
spawn/CMakeLists.txt registers this source as an entrypoint object with dependencies on file_actions, placement new where needed, spawn.h, and errno support.
