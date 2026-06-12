# Research: sources/linux/tools/testing/selftests/kcmp/kcmp_test.c

## Purpose

`kcmp_test.c` validates selected `kcmp()` comparisons across a parent and child process, including shared file descriptors, VM identity, and epoll target matching.

## Important APIs and Data Structures

- `sys_kcmp()` wraps `syscall(__NR_kcmp, ...)`.
- `struct kcmp_epoll_slot` describes the epoll entry checked by `KCMP_EPOLL_TFD`.
- The test uses a scratch file `kcmp-test-file`, a pipe, duplicated fd number `64`, and an epoll fd containing both pipe ends.
- Kselftest helpers print a three-test TAP plan and pass/fail counts.

## Control Flow

The parent creates a file, pipe, epoll instance, and duplicate fd, then forks. The child opens the same file path, prints sample `kcmp()` comparison results, checks that comparing the same file descriptor returns zero, checks that a process has the same VM as itself, and verifies that `KCMP_EPOLL_TFD` recognizes the duplicated pipe fd in the epoll set. The parent waits for the child.

## Dependencies

The file depends on Linux `kcmp` syscall support, `linux/kcmp.h`, epoll, fork/wait, filesystem write access for `kcmp-test-file`, and `kselftest.h`.

## Integration Points

It is built by the kcmp selftest Makefile and run by kselftest. The Makefile cleanup removes the scratch file after runs.

## Risks

The program returns success from the parent regardless of child exit status, so the harness relies primarily on the child's output/exit path. Security restrictions such as ptrace/Yama or missing syscall support can affect `kcmp()` behavior. Fixed duplicate fd 64 assumes that descriptor is available.

## Test and Build Signals

Build success is a compiled `kcmp_test`. Runtime success is three planned child checks passing with zero `kcmp()` comparisons where expected; failures print the unexpected return and errno text.
