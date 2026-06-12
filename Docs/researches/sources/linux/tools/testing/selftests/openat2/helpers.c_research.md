# Research: sources/linux/tools/testing/selftests/openat2/helpers.c

## Purpose
Implements shared wrappers and path comparison helpers for the openat2 selftests.

## Important APIs/Data Structures
Defines `needs_openat2()`, `raw_openat2()`, `sys_openat2()`, `sys_openat()`, `sys_renameat2()`, `touchat()`, `fdreadlink()`, `fdequal()`, and global `openat2_supported`.

## Control Flow
Wrappers translate syscall or libc errors into negative errno returns. A constructor validates `struct open_how` size, probes `openat2(2)` by opening `.`, and sets `openat2_supported`. Path comparison reads `/proc/self/fd/<fd>` symlinks and compares them to an expected path rooted at a dirfd.

## Dependencies
Depends on Linux syscall numbers, `helpers.h`, `/proc/self/fd`, kselftest exit helpers, `asprintf`, `readlink`, `openat`, and `renameat2`.

## Integration Points
All openat2 test binaries link this file, using its negative-errno conventions and feature probe to skip unsupported kernels cleanly.

## Risks
`fdequal()` compares textual procfs symlink targets, so unusual mount namespaces or path rendering can affect results. The constructor probe determines skip behavior for all tests in the process.

## Test/Build Signals
Build signal is successful linkage into each openat2 test binary. Runtime signal is `openat2_supported` controlling pass/skip behavior and helper assertions aborting via kselftest on unexpected helper failures.
