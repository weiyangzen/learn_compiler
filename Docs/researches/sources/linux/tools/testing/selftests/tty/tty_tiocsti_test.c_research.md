# Research: sources/linux/tools/testing/selftests/tty/tty_tiocsti_test.c

## Purpose
This kselftest harness program validates TIOCSTI permission behavior across PTY controlling-terminal state, the `dev.tty.legacy_tiocsti` sysctl, CAP_SYS_ADMIN, and file-descriptor passing via `SCM_RIGHTS`.

## Important APIs and Data Structures
It defines fixture `tiocsti`, fixture variants covering basic and fd-passing cases, helpers `send_fd_via_socket()`, `recv_fd_via_socket()`, `has_cap_sys_admin()`, `drop_all_privs()`, sysctl get/set helpers, and `test_tiocsti_injection()`. It uses libcap to inspect/drop capabilities and `openpty()`/`TIOCSCTTY` to create terminal scenarios.

## Control Flow
Fixture setup opens a PTY, records CAP_SYS_ADMIN and sysctl state, applies or skips based on variant requirements, and fixture teardown restores sysctl and closes FDs. The single fixture test forks: basic variants execute injection in a child, fd-passing variants have a child create/open the PTY and pass the slave fd to the privileged parent, then both paths compare ioctl results to the variant's expected errno.

## Dependencies
It depends on `kselftest_harness.h`, libcap, PTYs, Unix-domain sockets, `TIOCSTI`, `TIOCSCTTY`, `/proc/sys/dev/tty/legacy_tiocsti`, UID/GID 1000 for privilege dropping, and CAP_SYS_ADMIN when required.

## Integration Points
It integrates as a generated TTY selftest binary and documents the current-credentials security model in the kernel TIOCSTI path.

## Risks
The test mutates a global sysctl and must restore it. Environments without the sysctl, CAP_SYS_ADMIN, PTY support, or UID/GID 1000 will skip or fail. FD-passing cases intentionally demonstrate a security-sensitive behavior and rely on parent privileges.

## Test/Build Signals
The kselftest harness reports each fixture variant. Skips occur for missing sysctl, missing PTY, or missing initial CAP_SYS_ADMIN for privileged variants. Failures are mismatched ioctl result codes or child assertion exits.
