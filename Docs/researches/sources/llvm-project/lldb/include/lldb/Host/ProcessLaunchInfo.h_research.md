# Research: sources/llvm-project/lldb/include/lldb/Host/ProcessLaunchInfo.h

## Purpose
Declares the complete configuration object used to launch a process on the host.

## Important APIs/Data Structures
`ProcessLaunchInfo` derives from `ProcessInfo`. It manages file actions, PTY/pipe redirection, working directory, process plugin name, shell, launch flags, monitor callback, detach-on-error, listener, and environment/inheritance state.

## Control Flow
Clients populate launch info with executable/args inherited from `ProcessInfo`, append fd actions or request PTY/pipe setup, configure shell/plugin/working directory/flags, and pass it to `Host::LaunchProcess` or a `ProcessLauncher`. Monitor callbacks report exit signal/status.

## Dependencies
Uses `Flags`, `FileAction`, `Host`, platform PTY/file-action types, `PseudoTerminal`, `FileSpec`, and `ProcessInfo`.

## Integration Points
Primary contract between command/platform layers and host process launchers.

## Risks
File actions can conflict with PTY/pipe redirection. Shell expansion and separate process groups change launch semantics. Monitor callback defaults must not hide missing monitoring when required.

## Test/Build Signals
Tests should cover file action lookup, stdio suppression, PTY and pipe setup, working directory/shell/plugin flags, detach-on-error, and monitor callback behavior.
