# Research: sources/llvm-project/libc/src/spawn/posix_spawn_file_actions_addopen.cpp

## Purpose
Implements `posix_spawn_file_actions_addopen`, one of the POSIX spawn file-action management entrypoints.

## Important APIs/Data Structures
Public API is `int posix_spawn_file_actions_addopen(posix_spawn_file_actions_t *__restrict actions, int fd,
                    const char *__restrict path, int oflag, mode_t mode)`; internal data structures come from file_actions.h.

## Control Flow
Validates actions and fd, allocates SpawnFileOpenAction carrying the caller path pointer, flags, fd, and mode, appends it to the list, and returns EINVAL, EBADF, ENOMEM, or 0.

## Dependencies
Includes "posix_spawn_file_actions_addopen.h", "file_actions.h", "src/__support/CPP/new.h", "src/__support/alloc-checker.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", <spawn.h>.

## Integration Points
The actions produced here are later interpreted by linux/posix_spawn.cpp in the child process before execve.

## Risks
These functions return error numbers directly rather than setting libc_errno. Allocation failures and invalid fd checks must remain consistent with POSIX spawn expectations.

## Test/Build Signals
spawn/CMakeLists.txt registers this source as an entrypoint object with dependencies on file_actions, placement new where needed, spawn.h, and errno support.
