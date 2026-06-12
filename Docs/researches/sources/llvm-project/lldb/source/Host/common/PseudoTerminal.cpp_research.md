# Research: sources/llvm-project/lldb/source/Host/common/PseudoTerminal.cpp

## Purpose
`PseudoTerminal.cpp` implements POSIX pseudo-terminal management for LLDB. It opens primary and secondary pty devices, handles ownership and closing, discovers the secondary path, and can fork a child attached to a controlling terminal.

## Important APIs and Data Structures
`PseudoTerminal` stores `m_primary_fd` and `m_secondary_fd`. APIs include `OpenFirstAvailablePrimary`, `OpenSecondary`, `GetSecondaryName`, `Fork`, descriptor accessors, close methods, and release methods.

## Control Flow
`OpenFirstAvailablePrimary` calls `posix_openpt`, `grantpt`, and `unlockpt`, cleaning up on failure. `OpenSecondary` closes any existing secondary fd, obtains the secondary name, and opens it through `FileSystem::Instance().Open`. `GetSecondaryName` uses `ptsname_r` where available, with a mutex-protected `ptsname` fallback and an Apple availability branch. `Fork` opens a primary, forks, returns the child pid in the parent, and in the child creates a new session, opens the secondary, closes the primary, optionally sets the controlling tty with `TIOCSCTTY`, and duplicates the secondary over stdin/stdout/stderr.

## Dependencies
The file depends on `PseudoTerminal`, `Config`, `FileSystem`, LLVM error utilities, POSIX APIs, and optional `TIOCSCTTY`.

## Integration Points
`ProcessLaunchInfo::SetUpPtyRedirection` uses ptys for inferior stdio. Platform process launchers can use `Fork` to create terminal-attached child processes. Released descriptors are handed to other host abstractions that assume ownership.

## Risks
Child-side `Fork` returns `llvm::Error` values in code that is already in the child path, so callers must be designed for that unusual control flow. `GetSecondaryName` asserts valid primary fd and successful `ptsname_r`; failures may abort in debug builds. Descriptor ownership must be released explicitly when another object takes responsibility.

## Test/Build Signals
Build signals include `LLDB_ENABLE_POSIX`, `HAVE_PTSNAME_R`, Apple availability, and `TIOCSCTTY`. Tests should cover primary open failures, secondary open, name lookup, descriptor release/close ownership, fork parent/child behavior, and stdio duplication.
