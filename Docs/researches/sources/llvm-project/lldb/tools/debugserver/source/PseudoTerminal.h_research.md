# Research: sources/llvm-project/lldb/tools/debugserver/source/PseudoTerminal.h

## Purpose

This header declares the `PseudoTerminal` helper used to manage primary and secondary pseudo-terminal file descriptors and to fork child processes with terminal-routed stdio.

## Important APIs and Data Structures

- `invalid_fd` and `invalid_pid` sentinel constants define invalid descriptor and process values.
- `Status` enumerates success and detailed negative error codes for primary open, grant, unlock, secondary name/open, fork, session setup, controlling terminal acquisition, and stdio duplication failures.
- `ClosePrimary`, `CloseSecondary`, `OpenFirstAvailablePrimary`, `OpenSecondary`, `SecondaryName`, and `Fork` form the operational API.
- `PrimaryFD`, `SecondaryFD`, `ReleasePrimaryFD`, and `ReleaseSecondaryFD` expose descriptors and ownership transfer.
- Protected members `m_primary_fd` and `m_secondary_fd` let subclasses inspect or modify descriptor state.
- Copy construction and assignment are deleted.

## Control Flow

Callers typically construct an object, open the primary with `OpenFirstAvailablePrimary`, optionally open the secondary with `OpenSecondary`, and either use descriptor accessors or call `Fork`. Destruction closes descriptors still owned by the object. Release methods transfer descriptor ownership by returning the descriptor and marking the member invalid.

## Dependencies

The header includes `<fcntl.h>` for open flags, `<string>`, and `<termios.h>`. The implementation adds POSIX process, PTY, and ioctl dependencies.

## Integration Points

This class is a launch/stdio utility for debugserver components that need terminal semantics for an inferior process. Its status enum gives callers a compact way to map setup failures into launch errors or protocol responses. The descriptor release APIs integrate with code that needs the PTY beyond the helper object's lifetime.

## Risks

- The header includes `<string>` and `<termios.h>` but does not expose string or termios types in the public API shown here.
- Subclasses can mutate descriptor members directly, bypassing ownership invariants.
- `Status` includes `err_setsid_failed`, but the implementation does not currently report it.
- Descriptor ownership is manual after release; callers must close released descriptors themselves.

## Test and Build Signals

Header build coverage is simple POSIX C++ compilation. Tests should verify status enum values are stable for callers, release methods prevent destructor closes, copy operations are rejected, and the class can be used with common flags such as `O_RDWR | O_NOCTTY`.
