# Research: sources/llvm-project/lldb/examples/python/process_events.py

## Purpose
`process_events.py` is a command-line LLDB Python example that launches or attaches to a process asynchronously, listens for process state-change events, runs user-specified LLDB commands at launch/stop/crash/exit points, and optionally prints threads.

## Important APIs and Data Structures
`main(argv)` builds a large `optparse` interface: breakpoint expressions, architecture/platform, launch/stop/crash/exit commands, thread display, run count, timeout, environment, working directory, PID attach, name attach, and wait-for-launch attach. `print_threads()` displays each thread and its top frame when enabled. `run_commands()` sends command strings to `SBCommandInterpreter.HandleCommand()` through an `SBCommandReturnObject`.

The primary LLDB objects are `SBDebugger`, `SBCommandInterpreter`, `SBTarget`, `SBLaunchInfo`, `SBAttachInfo`, `SBProcess`, `SBListener`, `SBEvent`, and `SBError`.

## Control Flow
The file locates `lldb`, parses arguments, decides between launch and attach mode, creates an asynchronous debugger, and creates a target. For launch mode, requested breakpoints are installed before launch using `_regexp-break`; for attach-by-name/PID they are installed after the initial stopped event. Each run launches or attaches, then loops on `listener.WaitForEvent()`. Process events are classified by state. Stopped events run launch commands on the first stop and stop commands later, print threads, and continue. Exited/crashed/detached/unloaded states run the corresponding commands or mark the run done. At the end it drains stdout/stderr and kills the process.

## Dependencies
The script depends on `lldb`, `optparse`, `os`, `platform`, `sys`, and `subprocess`. The LLDB import fallback is Darwin-oriented but direct `PYTHONPATH` import works elsewhere.

## Integration Points
This is an external driver around LLDB's public SB API and command interpreter. It also uses the `_regexp-break` command-line shorthand instead of only direct breakpoint APIs, so command interpreter behavior is part of the integration.

## Risks
`run_commands()` references `options.stop_on_error` without receiving `options`; this works only accidentally if `options` is global, but here it is local to `main`, so command failures can raise `NameError`. The script always calls `process.Kill()` after draining output, even after normal exit or detach. Async event handling is broad but not exhaustive for every process/platform edge case. Attach modes reject `--run-count` values other than one.

## Test/Build Signals
No tests are included. Useful smoke tests are launching `/bin/ls` with a breakpoint and stop command, attach-by-PID to a controlled process, timeout handling, and command-failure behavior with and without `--ignore-errors`.
