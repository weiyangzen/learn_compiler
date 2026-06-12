# Research: sources/llvm-project/libc/src/signal/linux/sigdelset.cpp

## Purpose
Implements sigdelset by validating the set pointer and clearing the requested signal bit in sigset_t.

## Important APIs/Data Structures
Public API is int sigdelset(sigset_t *set, int signum); uses delete_signal.

## Control Flow
If the pointer is non-null and delete_signal accepts the number, returns 0. Otherwise sets EINVAL and returns -1.

## Dependencies
Includes "src/signal/sigdelset.h", "hdr/types/sigset_t.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h".

## Integration Points
Provides the exported delete operation over signal_utils' sigset_t bit layout helpers.

## Risks
The same NSIG and one-based-number risks as sigaddset apply.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
