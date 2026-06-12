# Research: sources/llvm-project/libc/src/signal/linux/sigfillset.cpp

## Purpose
Implements sigfillset by replacing the caller-provided sigset_t with the shared full_set value.

## Important APIs/Data Structures
Public API is int sigfillset(sigset_t *set); uses full_set.

## Control Flow
Null set sets EINVAL and returns -1; otherwise assigns an all-ones signal set and returns 0.

## Dependencies
Includes "src/signal/sigfillset.h", "hdr/types/sigset_t.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h".

## Integration Points
Provides the public initializer for masks passed to sigprocmask, pthread_sigmask, and sigaction.

## Risks
full_set fills the storage word with -1UL; correctness depends on sigset_t storage matching Linux signal mask width.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
