# Research: sources/llvm-project/libc/src/signal/linux/sigaltstack.cpp

## Purpose
Implements sigaltstack with libc-side validation before issuing SYS_sigaltstack.

## Important APIs/Data Structures
Public API is int sigaltstack(const stack_t *ss, stack_t *oss).

## Control Flow
If ss is provided, validates that only SS_DISABLE is set and size is at least MINSIGSTKSZ. Then invokes SYS_sigaltstack, maps negative syscall returns to libc_errno, and returns 0 or -1.

## Dependencies
Includes "src/signal/sigaltstack.h", "hdr/types/stack_t.h", "src/__support/libc_errno.h", "src/__support/macros/config.h", "src/signal/linux/signal_utils.h", "src/__support/common.h", <sys/syscall.h>.

## Integration Points
Connects signal alternate-stack management to the Linux syscall while preserving POSIX errno behavior.

## Risks
Flag validation and minimum-stack checks are local policy; overly strict handling of disabled stacks or wrong constants would reject valid programs.

## Test/Build Signals
The linux/CMakeLists.txt add_entrypoint_object lists this source, its implementation header, and required syscall/errno/helper dependencies; runtime tests should exercise success and invalid-argument paths.
