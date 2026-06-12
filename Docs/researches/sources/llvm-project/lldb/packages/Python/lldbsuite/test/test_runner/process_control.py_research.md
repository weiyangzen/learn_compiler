# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/test_runner/process_control.py

## Purpose

`process_control.py` provides process-management infrastructure for the LLDB test runner, including subprocess creation, timeout enforcement, soft and hard termination, stdout/stderr collection, and thread-safe `subprocess.Popen` wait/poll patching.

## Important APIs and Data Structures

- `CommunicatorThread` runs `process.communicate()` in a daemon thread and signals an event when complete.
- `timeout_to_seconds()` parses timeout strings with `s`, `m`, `h`, and `d` suffixes.
- `ProcessHelper` defines the platform abstraction for process creation and termination.
- `UnixProcessHelper` supports process groups, `SIGTERM`/`SIGQUIT` soft termination, `SIGKILL` hard termination, and signal-based exceptional-exit details.
- `WindowsProcessHelper` creates new process groups and treats nonzero hard-terminate returns as hard termination.
- `ProcessDriver` starts a child command, waits normally or with timeout, calls subclass hooks, and reports completion.
- `patch_up_subprocess_popen()` monkey-patches `subprocess.Popen.__init__`, `wait`, and `poll` with condition-protected versions.

## Control Flow

Callers typically instantiate a `ProcessDriver` subclass and call `run_command` or `run_command_with_timeout`. The driver creates a platform helper, starts the child process with piped I/O, launches a `CommunicatorThread`, and either waits indefinitely or waits for the requested timeout. On timeout, it invokes `on_timeout_pre_kill`, then attempts soft termination if supported and falls back to hard termination. Finally it invokes `on_process_exited` with command, captured output, timeout status, and return code.

## Dependencies

The module depends on `os`, `re`, `signal`, `subprocess`, `sys`, and `threading`. POSIX process behavior depends on `os.setpgid`, `os.killpg`, and signal constants; Windows behavior depends on `subprocess.CREATE_NEW_PROCESS_GROUP`.

## Integration Points

It is used by the LLDB test runner to execute dotest or test subprocesses robustly and to clean up process trees. The subclass hooks are integration points for logging, status reporting, and timeout diagnostics. The global Popen monkey patch affects all subprocess users after import.

## Risks

Monkey-patching `subprocess.Popen` globally is powerful and can conflict with other libraries if assumptions differ. POSIX process-group termination can affect all descendants in the group; disabling process groups can leave children alive. Soft termination may generate cores or be ignored. The Windows helper has less detailed exit classification than POSIX.

## Test/Build Signals

Runner tests should verify timeout parsing, normal completion, soft-kill and hard-kill paths, process-group cleanup, output collection, and exceptional-exit reporting. Runtime diagnostics include timeout messages from soft/hard kill attempts and the final `on_process_exited` callback values.
