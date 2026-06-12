# Research: sources/llvm-project/libc/src/signal/linux/sigaddset.cpp

## Purpose
Implements sigaddset by validating the set pointer and setting the requested signal bit in sigset_t.

## Important APIs/Data Structures
Public API is int sigaddset(sigset_t *set, int signum); uses add_signal.

## Control Flow
If the pointer is non-null and add_signal accepts the number, returns 0. Otherwise sets EINVAL and returns -1.

## Dependencies
Includes "src/signal/sigaddset.h", "hdr/types/sigset_t.h", "src/__support/common.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h".

## Integration Points
Provides the exported mutator over signal_utils' sigset_t bit layout helpers.

## Risks
Signal numbering is one-based and bounded by NSIG; off-by-one errors would corrupt the wrong signal bit.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
