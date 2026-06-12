# Research: sources/llvm-project/lldb/include/lldb/Host/PseudoTerminal.h

## Purpose
Declares POSIX-style pseudo-terminal management for launching and controlling inferior processes with terminal semantics.

## Important APIs/Data Structures
`PseudoTerminal`, primary/secondary fd constants, open/close/release methods, `Fork`, fd/name accessors, `OpenFirstAvailablePrimary`, and `OpenSecondary`.

## Control Flow
A caller opens a primary PTY, optionally opens the secondary, forks through the PTY helper, configures the child side, and transfers or closes descriptors as needed.

## Dependencies
Uses LLDB defines, LLVM `Error`, fcntl flags, and strings.

## Integration Points
Used by `ProcessLaunchInfo` and launchers for terminal redirection on non-Windows platforms.

## Risks
Descriptor ownership and fork-time behavior are delicate. PTY names and open flags vary by host. Release methods transfer responsibility and must be followed by caller-managed close.

## Test/Build Signals
Tests should cover PTY open/secondary name, release/close idempotence, fork setup where supported, and error paths for unavailable PTYs.
