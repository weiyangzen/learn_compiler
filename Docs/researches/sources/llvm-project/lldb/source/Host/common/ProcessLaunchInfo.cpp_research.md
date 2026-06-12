# Research: sources/llvm-project/lldb/source/Host/common/ProcessLaunchInfo.cpp

## Purpose
`ProcessLaunchInfo.cpp` implements LLDB's process launch configuration object. It manages file actions, working directory, shell launch conversion, pty/pipe redirection, launch flags, monitor callbacks, process plugin names, and resume counts.

## Important APIs and Data Structures
`ProcessLaunchInfo` extends `ProcessInfo` and stores working directory, shell, plugin name, flags, file actions, monitor callback, listener pointers, resume count, and a PTY object on non-Windows. Important APIs include `AppendCloseFileAction`, `AppendDuplicateFileAction`, `AppendOpenFileAction`, `AppendSuppressFileAction`, file-action lookup, `SetShell`, `SetLaunchInSeparateProcessGroup`, `SetShellExpandArguments`, `Clear`, `MonitorProcess`, `SetDetachOnError`, `SetUpPtyRedirection`, Windows `SetUpPipeRedirection`, and `ConvertArgumentsForLaunchingInShell`.

## Control Flow
Constructors initialize pty support and optional stdio file actions. File action appenders create `FileAction` or Windows-specific actions and add successful actions to the vector. `SetShell` resolves the shell executable and sets or clears the launch-in-shell flag. `SetUpPtyRedirection` checks which stdio descriptors are not redirected, opens a pty or pseudo console, and redirects free descriptors to the secondary side. `ConvertArgumentsForLaunchingInShell` builds shell arguments with `-c` or `/C`, optionally prefixes PATH for relative debug targets, uses `exec` on non-Windows shells, may route through `/usr/bin/arch` on Apple targets, shell-quotes arguments, and replaces the executable/arguments with the shell invocation.

## Dependencies
The file depends on `FileAction`, `FileSystem`, `HostInfo`, `PTY`, `WindowsFileAction` or POSIX flags, `Args`, `StreamString`, `ArchSpec`, LLDB logging, and LLVM filesystem/UTF support.

## Integration Points
Host and platform process launchers consume `ProcessLaunchInfo`. `Host::RunShellCommand` builds it for command execution. `MonitoringProcessLauncher` reads its executable and monitor callback. Debug launch paths use pty setup for inferior terminal IO.

## Risks
Shell conversion has platform-specific quoting and PATH behavior, so subtle argument changes can affect launched programs. PTY setup mutates file actions only for descriptors not already redirected. `MonitorProcess` logs monitor-thread errors but still returns true once a callback and pid exist. Apple architecture wrapping changes resume count.

## Test/Build Signals
Tests should cover file action creation and lookup, stdio redirection detection, shell flag behavior, shell argument quoting, first-arg-full-command mode, relative executable PATH prefix, pty redirection, Windows pipe redirection, monitor callback launch, and clear/reset behavior.
