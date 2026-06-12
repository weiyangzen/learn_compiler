# Research: sources/linux/arch/mips/kernel/access-helper.h

## Purpose
Provides tiny helpers that abstract fetching addresses and instructions from either user memory or kernel memory without duplicating the `get_user` vs `get_kernel_nofault` decision at each call site.

## Important APIs/Data Structures
Important inline helpers are `__get_addr`, `__get_inst16`, and `__get_inst32`.

## Control Flow
Each helper branches on the `user` flag and invokes the appropriate safe-access primitive, returning an error code instead of faulting directly while leaving the caller in control of higher-level exception handling.

## Dependencies
Depends on `linux/uaccess.h` and on callers that already know whether they are decoding user instructions or kernel instructions.

## Integration Points
Used by instruction-decoding or probing code that must inspect instruction streams safely, particularly in exception, branch-emulation, or probe-related paths.

## Risks
These helpers are simple but sit in fault-sensitive code. Passing the wrong `user` flag or pointer type can turn a recoverable decode into a kernel fault or a spurious userspace signal.

## Test/Build Signals
Build signal is inline compilation into callers. Runtime confidence comes from exception/probe paths that safely decode instructions in both user and kernel address spaces.
