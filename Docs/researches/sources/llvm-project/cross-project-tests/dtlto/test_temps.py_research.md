# Research: sources/llvm-project/cross-project-tests/dtlto/test_temps.py

## Purpose

`test_temps.py` coordinates DTLTO temporary-file tests by pausing a ThinLTO link after backend compilation and applying one of several actions before the linker cleanup phase.

## Important APIs/Data Structures

- `SIGNAL1` and `SIGNAL2` are `Path` objects for file-based synchronization.
- Actions are `kill`, `lock`, and `remove`.
- On Windows, `CreateFileW` is configured through `ctypes` to hold handles without `FILE_SHARE_DELETE`.
- The child command is launched with `subprocess.Popen`; process-group options differ by platform for `kill`.

## Control Flow

The script removes old signal files, starts the provided ThinLTO link command, waits for `send-signal1`, performs the requested action, touches `send-signal2`, and then returns either the child status or, for `kill`, success only when the child terminates nonzero.

## Dependencies

It depends on Python standard modules and, for `lock`, Windows kernel APIs via `ctypes`. It is designed to run with `local_codegen_and_wait.py` as the distributor so signal timing is deterministic.

## Integration Points

DTLTO lit tests can wrap linker commands with this script to inspect cleanup behavior when temps are removed, locked, or the link is interrupted. It directly manipulates the output directory passed as its first argument.

## Risks

Signal-file synchronization can deadlock under unexpected child failure, although early child exit is detected before action execution. `lock` is intentionally Windows-only; invoking it elsewhere is a hard error. The `remove` action deletes all non-`native.o` regular files in the output directory.

## Test/Build Signals

For `kill`, a nonzero child return is the expected success signal. For `lock` and `remove`, success is the wrapped command's eventual exit status after `send-signal2` lets DTLTO continue.
