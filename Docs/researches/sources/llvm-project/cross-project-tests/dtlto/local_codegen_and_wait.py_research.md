# Research: sources/llvm-project/cross-project-tests/dtlto/local_codegen_and_wait.py

## Purpose

`local_codegen_and_wait.py` is a small DTLTO distributor helper used to create a deterministic window after backend code generation has finished but before the link process exits and cleans up temporary files.

## Important APIs/Data Structures

- It reads the DTLTO job description JSON from `sys.argv[-1]`.
- `data["common"]["args"]` and each `job["args"]` form codegen commands.
- `send-signal1` and `send-signal2` files coordinate with `test_temps.py`.

## Control Flow

The script loads JSON, runs every backend command with `subprocess.check_call`, touches `send-signal1`, then polls until `send-signal2` exists before exiting.

## Dependencies

It depends on Python standard modules `json`, `subprocess`, `sys`, `time`, `os`, and `pathlib`. It expects to be invoked by a ThinLTO linker as a distributor and paired with the test harness script.

## Integration Points

`test_temps.py` watches `send-signal1`, performs a kill/lock/remove action, and then touches `send-signal2`. Together they test temporary-file behavior while DTLTO cleanup is pending.

## Risks

The polling loop can hang if the coordinator never creates `send-signal2`. Backend command failures propagate immediately via `check_call`, which is useful for test correctness but means signal files may not be produced.

## Test/Build Signals

A passing coordinated run executes all jobs, creates `send-signal1`, waits, observes `send-signal2`, and exits with status zero. Timeout or missing signal files indicate broken synchronization.
