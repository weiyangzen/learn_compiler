# Research: sources/linux/tools/perf/util/setns.c

## Purpose

This file provides a local `setns(int fd, int nstype)` wrapper for environments where libc may not expose `setns(2)` directly. It forwards the call to the kernel through `syscall(__NR_setns, fd, nstype)`.

## Important APIs/Data Structures

- `int setns(int fd, int nstype)` is the only API defined here.
- It includes `namespaces.h` for perf namespace-related declarations and uses `<sys/syscall.h>` for `__NR_setns`.

## Control Flow

The function has no internal branching. Callers pass a namespace file descriptor and namespace type mask; the wrapper invokes the raw syscall and returns the kernel result directly.

## Dependencies

The implementation depends on Linux syscall numbering and `unistd.h`'s `syscall()` function. It is Linux-specific and assumes `__NR_setns` is defined by the target headers.

## Integration Points

Perf uses namespace switching when observing processes in other namespaces, for example to read symbols or build IDs from a target's mount namespace. This wrapper gives the rest of the perf utility code a stable `setns()` symbol even on libc configurations without a prototype.

## Risks

- If the target system headers do not define `__NR_setns`, this file will not compile.
- Defining `setns` locally can conflict with libc if the build also exposes an equivalent symbol without guarding.
- The wrapper does not translate or normalize errors; callers must inspect the returned `-1` and `errno`.

## Test/Build Signals

- Compile on target libc/kernel-header combinations is the primary build signal.
- Runtime tests should call `setns()` with both invalid and valid namespace file descriptors and verify standard syscall return/error behavior.
