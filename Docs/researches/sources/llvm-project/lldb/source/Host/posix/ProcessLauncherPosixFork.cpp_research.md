# Research: sources/llvm-project/lldb/source/Host/posix/ProcessLauncherPosixFork.cpp

## Purpose
Launches POSIX inferior processes using `fork` and `execve`, applying LLDB launch flags, file actions, working directory, environment, optional ASLR disabling, process-group isolation, and debug tracing.

## Important APIs/Data Structures
Important helpers are `ForkFileAction`, `ForkLaunchInfo`, `ChildFunc`, `DisableASLR`, `DupDescriptor`, and `ProcessLauncherPosixFork::LaunchProcess`. `ForkLaunchInfo` snapshots launch information into fork-safe strings, argv/envp pointers, flags, and file actions before `fork`.

## Control Flow
The parent creates a pipe for child error reporting, snapshots launch data, and forks. The child closes the read end, runs `ChildFunc`, applies process group, file actions, cwd, ASLR and signal-mask changes, optional setgid drop and ptrace setup, then calls `execve`. If any child operation fails, it writes a text error to the pipe and exits. The parent closes the write end, reads the pipe until EOF, returns `HostProcess(pid)` on empty output, or waits for the failed child and returns an error.

## Dependencies
Uses `ProcessLaunchInfo`, `FileAction`, `PipePosix`, `HostProcess`, `FileSystem`, `Status`, LLVM errno/filesystem helpers, and POSIX `fork`, `execve`, `dup2`, `close`, `chdir`, `setpgid`, `ptrace`, `waitpid`, `sigmask`, and Linux `personality`.

## Integration Points
This is the host launcher used by POSIX LLDB configurations when spawning local inferiors. It integrates file action setup with process monitoring and debug attach/trace flow.

## Risks
Child-side code must remain async-signal-safe because it runs after `fork` in potentially multithreaded contexts; the debug path explicitly has less-safe `/proc/self/fd` iteration. File descriptor cleanup differs between debug and non-debug launches. ASLR disabling is Linux-specific. Error reporting is string-based over a pipe and assumes the child exits after failures.

## Test/Build Signals
Tests should cover launch success, cwd/env/argv propagation, file actions, debug launch, failed exec error reporting, ASLR flag behavior, and descriptor leak prevention. Build signals include `ptrace` variants, Linux `personality`, and `/proc` availability.
