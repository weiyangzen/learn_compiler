# Research: sources/llvm-project/lldb/tools/debugserver/source/PseudoTerminal.cpp

## Purpose

This file implements `PseudoTerminal`, an RAII helper for opening a POSIX pseudo-terminal pair and for forking a child whose standard input, output, and error are connected to the secondary side.

## Important APIs and Data Structures

- The constructor initializes primary and secondary file descriptors to `invalid_fd`.
- The destructor closes owned primary and secondary descriptors.
- `ClosePrimary` and `CloseSecondary` close descriptors and reset their members.
- `OpenFirstAvailablePrimary(oflag)` calls `posix_openpt`, `grantpt`, and `unlockpt`.
- `OpenSecondary(oflag)` resolves `ptsname` from the primary and opens the secondary side.
- `SecondaryName()` returns the `ptsname` result for the current primary.
- `Fork(Status &error)` opens a primary, forks, and in the child creates a new session, opens the secondary, optionally makes it the controlling terminal, and duplicates it onto stdin/stdout/stderr.

## Control Flow

Opening a PTY starts with the primary side, grants access, and unlocks the secondary. Opening the secondary first closes any previous secondary descriptor, then opens the path reported by `ptsname`. `Fork` performs primary setup before `fork`; the child calls `setsid`, opens the secondary, closes the primary, optionally issues `TIOCSCTTY`, and then performs three `dup2` calls. The parent leaves descriptors owned by the object and returns the child pid.

## Dependencies

The implementation depends on `PseudoTerminal.h`, `<cstdlib>`, `<sys/ioctl.h>`, and `<unistd.h>`. It uses POSIX APIs: `posix_openpt`, `grantpt`, `unlockpt`, `ptsname`, `open`, `close`, `fork`, `setsid`, `ioctl`, and `dup2`.

## Integration Points

Debugserver launch code can use this helper to give an inferior process terminal-backed stdio while retaining the primary descriptor for communication. `ReleasePrimaryFD` and `ReleaseSecondaryFD` from the header let callers take ownership of descriptors after setup.

## Risks

- `ClosePrimary` and `CloseSecondary` only close descriptors greater than zero; descriptor `0` is treated as invalid even though it can be a valid file descriptor.
- `Fork` calls `setsid()` but does not check its return value or set `err_setsid_failed`, despite that status existing in the header.
- In the child, errors after `fork` are stored in the local `error` reference but there is no immediate exit path; callers must handle child-side return semantics carefully.
- `SecondaryName()` returns static storage from `ptsname`, so callers must copy it if they need stable storage across later calls.
- Parent-side fork failure leaves the primary open until object destruction or explicit close.

## Test and Build Signals

Build coverage requires POSIX PTY functions and optional `TIOCSCTTY`. Runtime tests should cover successful PTY open, secondary open failure paths, descriptor release ownership, child stdio redirection, and close behavior for low-numbered descriptors. Error-code tests can force failures in `posix_openpt`, `grantpt`, `unlockpt`, `ptsname`, `open`, `fork`, and `dup2`.
