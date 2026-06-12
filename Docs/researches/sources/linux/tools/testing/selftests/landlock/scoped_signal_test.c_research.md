# Research: sources/linux/tools/testing/selftests/landlock/scoped_signal_test.c

## Purpose
Tests `LANDLOCK_SCOPE_SIGNAL` for process signals, thread signaling, setuid credential updates, and file-owner-driven `SIGURG` delivery.

## Important APIs/Data Structures
Uses `create_scoped_domain()`, `kill`, `raise`, `pthread_kill`, `setuid`, `fcntl(F_SETOWN)`, UNIX stream sockets with `MSG_OOB`, and fixtures for signal variants and fown sandbox timing.

## Control Flow
Initial tests show a child can signal its parent before scoping and is denied after scoping while self-signaling remains allowed. Shared `scoped_domains` variants check parent/child domain directionality. Thread tests verify Landlock signal scoping does not block same-process thread signaling and cooperates with libc `setuid()`. The `fown` fixture checks whether `SIGURG` sent through socket ownership crosses domains depending on when sandboxing occurs.

## Dependencies
Depends on `common.h`, `scoped_common.h`, `scoped_base_variants.h`, pthreads, signals, and UNIX sockets.

## Integration Points
Shares the same base variant matrix as ptrace and abstract UNIX tests and extends scope coverage to signal paths beyond direct `kill()`.

## Risks
Signal tests are race-prone, so pipe synchronization and volatile `sig_atomic_t` flags are important. `F_SETOWN` and urgent-data behavior are uncommon paths and kernel-version sensitive.

## Test/Build Signals
Passing tests produce expected `EPERM` only for scoped cross-domain signals, successful same-thread/process signals, and correct child exit status.
